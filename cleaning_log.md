# Data Cleaning Log

## 1. Unlisted WAV file
- wav/lv_0225.wav: Ignored because it has no CSV row.

## 2. Missing WAV files
- LV-0223: Dropped because wav/lv_0223.wav is missing.
- LV-0224: Dropped because wav/lv_0224.wav is missing.

## 3. Duplicate recordings
- LV-0219: Duplicate of LV-0003.
- LV-0221: Duplicate of LV-0017.
- LV-0220: Duplicate of LV-0126.
- LV-0222: Duplicate of LV-0132.
- LV-0217: Duplicate of LV-0156.
- LV-0218: Duplicate of LV-0163.

## 4. Missing labels
- LV-0006, LV-0008, LV-0052, LV-0058, LV-0104, LV-0180:
  Held aside for prediction.

## 5. Flat recordings
- LV-0009, LV-0141, LV-0166, LV-0184:
  Dropped because standard deviation was below 0.01 g.

## 6. Saturated recordings
- LV-0046, LV-0076, LV-0121, LV-0136, LV-0176:
  Dropped because at least three consecutive samples reached the 16-bit limit.

## 7. Label corrections
- Standardized technician spellings into normal, bearing_wear, belt_slip and misalignment.
- No original WAV files were modified.
