SSB Auto-Detect Alignment (n79, 20 MHz, SCS 30 kHz)

Purpose
- Provide a repeatable method to calculate SSB placement and update DU/VSA
  parameters so PBCH decode works without forcing kSSB = 0.

Scope
- Band n79, 20 MHz, 51 PRB, SCS 30 kHz (FR1).

Inputs (from DU config)
- absoluteFrequencySSB (ARFCN)
- dl_absoluteFrequencyPointA (ARFCN)
- dl_subcarrierSpacing (SCS index; 1 for 30 kHz)

Key concepts
- SSB must be on the synchronization raster for the band; otherwise auto-detect
  or PBCH decode can fail.
- For FR1, OAI expresses kSSB and offsetToPointA in 15 kHz units even when SSB
  SCS is 30 kHz.

Calculate absoluteFrequencySSB (ARFCN)
- Convert desired SSB center frequency to ARFCN (FR1 > 3 GHz):
  - f_MHz = 3000 + 0.015 * (ARFCN - 600000)
  - ARFCN = 600000 + (f_MHz - 3000) / 0.015
- Then snap to the synchronization raster for the band and SCS.
  - For n79 with SCS 30 kHz, valid SSBs follow the sync-raster grid
    (GSCN step 16). Use OAI check_ssb_raster() or band tables to pick
    the nearest raster-compliant ARFCN.
- Example (raster-clean):
  - Target SSB center = 4769.760 MHz
    - This is the center frequency corresponding to ARFCN 717984 using the
      FR1 formula (15 kHz raster for > 3 GHz). It is a sync-raster valid SSB
      frequency for n79 with SCS 30 kHz, and aligns with Point-A at 4760.82 MHz
      (ARFCN 717388) plus the 20 MHz carrier placement (51 PRB, 9.18 MHz half
      bandwidth).
    - Reference: 3GPP TS 38.104 (NR-ARFCN formula and raster), and OAI
      check_ssb_raster() implementation in common/utils/nr/nr_common.c.
  - ARFCN = 600000 + (4769.760 - 3000) / 0.015 = 717984

Formulas (OAI / 3GPP aligned)
- scaled_abs_diff = (SSB_ARFCN - PointA_ARFCN) / 2
- offsetToPointA = ((scaled_abs_diff / 12) - 10) * 2        (15 kHz units)
- kSSB           = (scaled_abs_diff % 12) * 2               (15 kHz units)
- ssb_start_sc   = 12 * (offsetToPointA / 2) + (kSSB / 2)   (30 kHz RE index)

Example (raster-clean n79)
- SSB_ARFCN    = 717984
- PointA_ARFCN = 717388
- scaled_abs_diff = (717984 - 717388) / 2 = 298
- offsetToPointA  = ((298 / 12) - 10) * 2 = 28
- kSSB            = (298 % 12) * 2 = 20
- ssb_start_sc    = 12 * (28/2) + (20/2) = 178

Parameter updates
1) DU config (gNB)
   - Ensure absoluteFrequencySSB is sync-raster compliant.
   - Example update (n79, 20 MHz):
     absoluteFrequencySSB = 717984
     dl_absoluteFrequencyPointA = 717388

2) VSA settings
   - Common SCS: 30 kHz
   - RB Offset (offsetToPointA): 28 (15 kHz units)
   - kSSB: 20 (15 kHz units)
   - RF center: 4.770 GHz
   - Point-A offset: -9.18 MHz (if the field exists)

Notes
- If PBCH only decodes with kSSB = 0, the most common cause is a mismatch
  between SSB raster and Point-A (RB Offset).
- Always verify the DU runtime values in logs if decode still fails:
  "ssb_OffsetPointA" and "ssb_SubcarrierOffset".

References
- 3GPP TS 38.104: NR-ARFCN and frequency raster.
- 3GPP TS 38.211, section 7.4.3.1: SSB placement and kSSB.
- 3GPP TS 38.213, chapter 13: SSB raster constraints.
- OAI implementation: common/utils/nr/nr_common.c
