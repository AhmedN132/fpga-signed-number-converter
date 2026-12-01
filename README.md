# 4-bit signed-number converter

Gate-level signed representation conversion with AND, OR and NOT gates.

## Platform
- Quartus Prime Lite 18.1
- DE10-Lite / MAX 10 `10M50DAF484C7G`
- Original schematic-based design (BDF)

## Schematic
![Quartus schematic](schematic.png)

## Build and run
1. Install Quartus Prime Lite with MAX 10 device support.
2. Open `converter.qpf` and confirm `converter` is the top-level entity.
3. Run Processing > Start Compilation.
4. Use Quartus Programmer and USB-Blaster to load the generated SOF on the DE10-Lite.
5. Apply the inputs and compare with the reference cases.

Original compilation evidence: [build summary](build-summary.txt). No new Quartus compilation was performed during packaging.

## Project files
- `converter.bdf`
- `converter.qpf`
- `converter.qsf`

## FPGA pin assignments
| Signal | Pin |
|---|---|
| `a0` | `PIN_C10` |
| `a1` | `PIN_C11` |
| `a2` | `PIN_D12` |
| `a3` | `PIN_C12` |
| `b0` | `PIN_A8` |
| `b1` | `PIN_A9` |
| `b2` | `PIN_A10` |
| `b3` | `PIN_B10` |

## Verification
Calculated reference vectors based on the schematic mapping: sign-magnitude to two's complement, with 1000 mapped to 0000. The original lab specification was not supplied; confirm representation labels before publication.

The author confirms the designs were tested on paper and worked. Original handwritten records were not supplied; newly calculated vectors are reference cases, not independently observed measurements.

- [Test cases (PDF)](test-cases.pdf)
- [Test cases (CSV)](test-cases.csv)

## Credits
University of Calgary ENEL 353 coursework. Ahmed Nasr. Confirm collaborator attribution before publishing.

Publish only with course and collaborator permission. Original vendor notices are retained.
