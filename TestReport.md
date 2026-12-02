# COA MASM x86 Starter — Test Report

## Project: MASM-P10 — Lookup Table Data Reconstruction Engine

## Test Results

| Test ID | Result | Observed Results / Notes |
|---------|--------|--------------------------|
| T01 — Normal | Pass | Decoded: 65535, 10, 40, 65535, 20, 30<br>Offsets: 14, 0, 6, 14, 2, 4<br>Total: 131170 |
| T02 — All zero | Pass | Decoded: 0, 0, 0, 0, 0, 0<br>Offsets: 0, 0, 0, 0, 0, 0<br>Total: 0 |
| T03 — Maximum accumulation | Pass | Decoded: 65535, 65535, 65535, 65535, 65535, 65535<br>Offsets: 14, 14, 14, 14, 14, 14<br>Total: 393210 |
| T04 — Ascending indices | Pass | Decoded: 1, 2, 3, 4, 5, 6<br>Offsets: 0, 2, 4, 6, 8, 10<br>Total: 21 |
| T05 — Descending indices | Pass | Decoded: 8, 7, 6, 5, 4, 3<br>Offsets: 14, 12, 10, 8, 6, 4<br>Total: 33 |
| T06 — Repeated table values | Pass | Decoded: 9, 9, 9, 9, 9, 9<br>Offsets: 0, 14, 2, 12, 4, 10<br>Total: 54 |
| T07 — Mixed boundaries | Pass | Decoded: 0, 65535, 0, 65535, 0, 65535<br>Offsets: 0, 2, 4, 6, 8, 10<br>Total: 196605 |
| T08 — Repeated nonsequential access | Pass | Decoded: 400, 400, 100, 800, 400, 200<br>Offsets: 6, 6, 0, 14, 6, 2<br>Total: 2300 |

## Summary
- **Passed**: 8
- **Failed**: 0
- **Not run**: 0

All 8 test cases passed successfully.

## Notes
- Test cases are based on the public test cases specified in the project documentation
- All decoded values, byte offsets, and totals match the expected results
- Memory state is preserved (lookupTable and encodedIndices unchanged)
- 32-bit accumulator prevents overflow in T03 (maximum accumulation)

## Evidence Files
Screenshots for each test case are stored in the Evidence folder:
- Console output screenshots: T01_ConsoleOutput.png through T08_ConsoleOutput.png
- Debugger evidence screenshots: T01_DebuggerEvidence.png through T08_DebuggerEvidence.png