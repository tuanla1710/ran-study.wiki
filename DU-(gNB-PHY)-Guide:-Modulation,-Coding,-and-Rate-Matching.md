# DU (gNB PHY) Guide: Modulation, Coding, and Rate Matching

This note maps **where and how** OpenAirInterface (OAI) NR DU/gNB PHY implements:

- **Channel coding** (LDPC encoder/decoder)
- **Rate matching / de-matching** (LDPC RM)
- **Interleaving / deinterleaving**
- **Scrambling / unscrambling**
- **Modulation / demodulation (LLR computation)**

Focus is the **DU-side gNB PHY** (downlink PDSCH, uplink PUSCH). Paths are **relative to project root**.

---

## 1. Big picture (what happens per slot)

### Downlink (PDSCH): bits → QAM symbols → resource mapping → txdataF

1. MAC scheduler produces a DL PDSCH PDU (MCS, TBS, RB allocation, layers, DMRS config, RV…).
2. PHY does **TB CRC + segmentation + LDPC encode + rate match + interleave** into a bitstream.
3. PHY does **scrambling** and then **QAM modulation** into complex symbols.
4. PHY does **layer mapping + precoding + RE mapping** into `gNB->common_vars.txdataF` (frequency domain).

### Uplink (PUSCH): rxdataF → equalize → LLRs → de-rate-match → LDPC decode → TB bytes

1. PHY extracts PUSCH REs, estimates channel, equalizes.
2. PHY computes **LLRs** (QPSK/16/64/256QAM).
3. PHY does **unscrambling** of LLRs, and **LDPC de-rate-matching + LDPC decode**.
4. PHY outputs decoded TB bytes (and CRC result) into the gNB HARQ buffers → MAC UL indication.

---

## 2. Downlink chain (gNB PDSCH): coding + rate matching + modulation

### 2.1 PDSCH top-level entry: `nr_generate_pdsch()`

- **File**: `openair1/PHY/NR_TRANSPORT/nr_dlsch.c`
- **Function**: `nr_generate_pdsch(processingData_L1tx_t *msgTx, int frame, int slot)`

Key step: it calls the DL coding pipeline:

- `nr_dlsch_encoding(gNB, msgTx, frame, slot, frame_parms, output, ...)`

See:

```775:855:openair1/PHY/NR_TRANSPORT/nr_dlsch.c
void nr_generate_pdsch(processingData_L1tx_t *msgTx, int frame, int slot)
{
  // ...
  if (nr_dlsch_encoding(gNB, msgTx, frame, slot, frame_parms, output, ... ) == -1) return;
  unsigned char *output_ptr = output;
  for (int dlsch_id = 0; dlsch_id < msgTx->num_pdsch_slot; dlsch_id++)
    output_ptr += do_one_dlsch(output_ptr, gNB, msgTx->dlsch[dlsch_id], slot);
}
```

So: **`nr_dlsch_encoding()` produces the coded bits**, and **`do_one_dlsch()` does scrambling + modulation + mapping**.

### 2.2 Coding + rate matching entry: `nr_dlsch_encoding()`

- **File**: `openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c`
- **Function**: `int nr_dlsch_encoding(PHY_VARS_gNB *gNB, processingData_L1tx_t *msgTx, ...)`

What it does per TB (per `dlsch_id`):

- **CRC add** (16-bit or 24-bit depending on TBS)
- **Segmentation**: `nr_segmentation(...)` → code blocks `C`, block size `K`, lifting `Z`, filler `F`
- Computes `G` and per-segment `E` (rate-matching output length)
- Fills a `nrLDPC_slot_encoding_parameters_t` and calls:
  - `gNB->nrLDPC_coding_interface.nrLDPC_coding_encoder(&slot_parameters);`

Snippets:

```109:304:openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c
int nr_dlsch_encoding(PHY_VARS_gNB *gNB, processingData_L1tx_t *msgTx, int frame, uint8_t slot, ... )
{
  // ... CRC (crc16/crc24a) into harq->b ...
  TB_parameters->Kb = nr_segmentation(harq->b, harq->c, B, &TB_parameters->C, &TB_parameters->K, &TB_parameters->Z, &TB_parameters->F, TB_parameters->BG);
  // ... compute TB_parameters->G and each segment_parameters->E ...
  gNB->nrLDPC_coding_interface.nrLDPC_coding_encoder(&slot_parameters);
}
```

### 2.3 LDPC encoder internal: LDPC → rate matching → interleaving

The default SW LDPC encoder path (one implementation) is in:

- **LDPC segment encoder**: `openair1/PHY/CODING/nrLDPC_coding/nrLDPC_coding_segment/nrLDPC_coding_segment_encoder.c`

Inside each task (encodes up to 8 code blocks), the key steps are:

1. `LDPCencoder(c, d, impp)` → coded bits `d` (systematic + parity)
2. `nr_rate_matching_ldpc(...)` → bit-selection + repetition into `e[ ]`
3. `nr_interleaving_ldpc(E, Qm, e, f)` → interleave (bit interleaver for modulation order)

See:

```224:356:openair1/PHY/CODING/nrLDPC_coding/nrLDPC_coding_segment/nrLDPC_coding_segment_encoder.c
LDPCencoder(c, d, impp);
nr_rate_matching_ldpc(Tbslbrm, impp->BG, impp->Zc, d, e, impp->n_segments, impp->F, impp->K - impp->F - 2*impp->Zc, rv_index, Emax);
nr_interleaving_ldpc(E, mod_order, e, f);
```

### 2.4 Rate matching implementation: `nr_rate_matching_ldpc()`

- **File**: `openair1/PHY/CODING/nrLDPC_coding/nrLDPC_coding_segment/nr_rate_matching.c`
- **Function**: `nr_rate_matching_ldpc(...)`

Key logic:

- Computes `N` = \(66Z\) (BG1) or \(50Z\) (BG2)
- Computes `Ncb` from LBRM (`Tbslbrm`) or full `N`
- Computes starting index `k0` from RV (`index_k0[BG-1][rvidx]`)
- Copies bits, skips filler region, repeats if needed to reach `E`

```516:610:openair1/PHY/CODING/nrLDPC_coding/nrLDPC_coding_segment/nr_rate_matching.c
int nr_rate_matching_ldpc(uint32_t Tbslbrm, uint8_t BG, uint16_t Z, uint8_t *d, uint8_t *e, uint8_t C,
                          uint32_t F, uint32_t Foffset, uint8_t rvidx, uint32_t E)
{
  uint32_t N = (BG == 1) ? (66 * Z) : (50 * Z);
  uint32_t Ncb = (Tbslbrm == 0) ? N : min(N, 3*Tbslbrm/(2*C));
  uint32_t ind = (index_k0[BG - 1][rvidx] * Ncb / N) * Z;
  // ... skip filler, memcpy, then repetition loop until k==E ...
}
```

### 2.5 Scrambling + modulation: `do_one_dlsch()`

- **File**: `openair1/PHY/NR_TRANSPORT/nr_dlsch.c`
- **Function**: `static int do_one_dlsch(unsigned char *input_ptr, PHY_VARS_gNB *gNB, NR_gNB_DLSCH_t *dlsch, int slot)`

It takes the already-coded/interleaved bits (`input_ptr`), then:

1. **Scramble** (Gold sequence) via:
   - `nr_pdsch_codeword_scrambling(...)` → wraps `nr_codeword_scrambling(...)`
   - **Implementation**: `openair1/PHY/NR_TRANSPORT/nr_scrambling.c`
2. **Modulate** via:
   - `nr_modulation(scrambled_output, encoded_length, Qm, ...)`
   - **Implementation**: `openair1/PHY/MODULATION/nr_modulation.c`

```549:670:openair1/PHY/NR_TRANSPORT/nr_dlsch.c
uint32_t scrambled_output[(encoded_length >> 5) + 4];
nr_pdsch_codeword_scrambling(input_ptr, encoded_length, codeWord, rel15->dataScramblingId, rel15->rnti, scrambled_output);
nr_modulation(scrambled_output, encoded_length, Qm, (int16_t *)mod_symbs[codeWord]);
```

Then it does layer mapping, precoding, and RE mapping into `txdataF`.

---

## 3. Uplink chain (gNB PUSCH): demod (LLRs) + de-rate-match + LDPC decode

### 3.1 Demodulation and LLR computation: `nr_ulsch_demodulation.c`

- **File**: `openair1/PHY/NR_TRANSPORT/nr_ulsch_demodulation.c`
- This file handles **RE extraction**, **channel compensation**, and **LLR generation** for PUSCH.

LLR computation itself is dispatched by modulation order:

- **File**: `openair1/PHY/NR_TRANSPORT/nr_ulsch_llr_computation.c`
- **Function**: `nr_ulsch_compute_llr(...)` calls:
  - `nr_qpsk_llr`, `nr_16qam_llr`, `nr_64qam_llr`, `nr_256qam_llr`

```41:67:openair1/PHY/NR_TRANSPORT/nr_ulsch_llr_computation.c
void nr_ulsch_compute_llr(..., uint8_t mod_order)
{
  switch(mod_order) {
    case 2: nr_qpsk_llr(...); break;
    case 4: nr_16qam_llr(...); break;
    case 6: nr_64qam_llr(...); break;
    case 8: nr_256qam_llr(...); break;
  }
}
```

### 3.2 Unscrambling (LLRs): `nr_ulsch_unscrambling()` / precomputed sequence

- **Unscrambling primitive**: `nr_codeword_unscrambling()` in `openair1/PHY/NR_TRANSPORT/nr_scrambling.c`
- **gNB helper**: `nr_ulsch_unscrambling()` in `openair1/PHY/NR_TRANSPORT/nr_ulsch.c` wraps it.

For performance, the demodulation code can precompute the scrambling sign sequence:

- `nr_codeword_unscrambling_init(scramblingSequence, G, 0, data_scrambling_id, rnti)` (seen in `nr_ulsch_demodulation.c`)

### 3.3 LDPC decoding entry: `nr_ulsch_decoding()`

- **File**: `openair1/PHY/NR_TRANSPORT/nr_ulsch_decoding.c`
- **Function**: `nr_ulsch_decoding(...)` (gNB)

Key steps (per TB / per segment):

- `nr_segmentation(...)` to get `C, K, Z, F` (mirrors DL side)
- For each segment:
  - Computes `E` (rate matching length) and decoder parameters
  - Assigns `segment_parameters->llr` to the LLR buffer slice
  - Assigns `segment_parameters->d` / `c` buffers in HARQ process
- Calls the LDPC decoder interface:
  - `phy_vars_gNB->nrLDPC_coding_interface.nrLDPC_coding_decoder(&slot_parameters);`

See:

```241:316:openair1/PHY/NR_TRANSPORT/nr_ulsch_decoding.c
segment_parameters->E = nr_get_E(...);
segment_parameters->llr = ulsch_llr + r_offset;
segment_parameters->d = harq_process->d[r];
segment_parameters->c = harq_process->c[r];
// ...
int ret_decoder = phy_vars_gNB->nrLDPC_coding_interface.nrLDPC_coding_decoder(&slot_parameters);
```

### 3.4 De-rate-matching: `nr_rate_matching_ldpc_rx()`

The de-rate-matching (soft combining + placement into circular buffer `d`) is done inside the LDPC segment decoder:

- **File**: `openair1/PHY/CODING/nrLDPC_coding/nrLDPC_coding_segment/nr_rate_matching.c`
- **Function**: `nr_rate_matching_ldpc_rx(...)`

It:

- Computes `N`, `Ncb`, `k0` (RV-dependent), same as TX
- Clears `d` (when `clear==1`)
- Adds `soft_input[k]` into `d[ind]` (soft-combining) while skipping filler region
- Repeats for repetitions when \(E\) exceeds available unique bits

And it’s called from:

- **File**: `openair1/PHY/CODING/nrLDPC_coding/nrLDPC_coding_segment/nrLDPC_coding_segment_decoder.c`

```160:176:openair1/PHY/CODING/nrLDPC_coding/nrLDPC_coding_segment/nrLDPC_coding_segment_decoder.c
if (nr_rate_matching_ldpc_rx(tbslbrm, BG, Z, d, harq_e, C, rv_index, *d_to_be_cleared, E, F, K - F - 2*Z) == -1) { ... }
```

After de-rate-matching, the decoder builds the LDPC input vector (handles filler bits), then runs LDPC iterations (see `openair1/PHY/CODING/nrLDPC_decoder/`).

---

## 4. “Where is MCS / coding rate used?”

In OAI, **MCS/Qm/TBS/RV/layers/RB allocation** arrive in PHY via **nFAPI PDUs** (even monolithic), e.g.:

- DL: `nfapi_nr_dl_tti_pdsch_pdu_rel15_t` inside `NR_DL_gNB_HARQ_t->pdsch_pdu`
- UL: `nfapi_nr_pusch_pdu_t` inside `NR_UL_gNB_HARQ_t->ulsch_pdu`

PHY uses those fields to compute:

- **`Qm`** (modulation order) → controls interleaving + modulation + LLR computation
- **`G`** (coded bits available in RE grid) → controls rate matching
- **`rv_index`** → controls `k0` for (de)rate matching
- **`BG` / Z / F** → LDPC base graph and lifting derived from segmentation / config

---

## 5. File index (quick)\n+

- **PDSCH generation + mapping**: `openair1/PHY/NR_TRANSPORT/nr_dlsch.c` (`nr_generate_pdsch()`, `do_one_dlsch()`)\n+- **DL TB/CB coding**: `openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c` (`nr_dlsch_encoding()`)\n+- **Scrambling**: `openair1/PHY/NR_TRANSPORT/nr_scrambling.c` (`nr_codeword_scrambling()`, `nr_codeword_unscrambling()`, `*_init()`)\n+- **Modulation mapper**: `openair1/PHY/MODULATION/nr_modulation.c` (`nr_modulation()`)\n+- **LDPC encoder tasks**: `openair1/PHY/CODING/nrLDPC_coding/.../nrLDPC_coding_segment_encoder.c`\n+- **LDPC decoder tasks**: `openair1/PHY/CODING/nrLDPC_coding/.../nrLDPC_coding_segment_decoder.c`\n+- **Rate match / de-match**: `openair1/PHY/CODING/nrLDPC_coding/.../nr_rate_matching.c` (`nr_rate_matching_ldpc`, `nr_rate_matching_ldpc_rx`)\n+- **PUSCH demod + equalization**: `openair1/PHY/NR_TRANSPORT/nr_ulsch_demodulation.c`\n+- **LLR computation**: `openair1/PHY/NR_TRANSPORT/nr_ulsch_llr_computation.c` (`nr_ulsch_compute_llr()`)\n+- **UL decoding orchestration**: `openair1/PHY/NR_TRANSPORT/nr_ulsch_decoding.c`\n+
