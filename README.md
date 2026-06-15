# RISC-V Instruction Inspector

An interactive tool for examining how RV32I assembly instructions are encoded as 32-bit machine instructions. It was built for use in CSCI 26000, Computer Architecture II.

The inspector displays the standard RISC-V instruction formats and highlights the format used by the entered instruction. Assembly operands are visually linked to their corresponding encoded fields, and the resulting machine code is shown in both binary and hexadecimal.

## Features

- Displays the R, I, S, SB, U, and UJ instruction formats
- Identifies and fills the format used by the entered instruction
- Color-codes destination, source, immediate, and fixed fields
- Shows the complete 32-bit binary encoding
- Shows the binary-to-hexadecimal conversion
- Runs entirely in the browser with no dependencies or network requests

## Supported Instructions

- **R-Type:** `add`, `sub`, `and`, `or`, `xor`, `sll`, `srl`, `sra`, `slt`, `sltu`
- **I-Type:** `addi`, `andi`, `ori`, `xori`, `slli`, `srli`, `srai`, `slti`, `sltiu`
- **Loads:** `lb`, `lh`, `lw`, `lbu`, `lhu`
- **Stores:** `sb`, `sh`, `sw`

The SB-, U-, and UJ-Type formats are currently included as references, but their instructions are not yet encoded.

## Running Locally

Open `index.html` in a web browser. No installation or build step is required.

## Tests

Open `tests.html` in a browser to run the test suite. The tests cover known instruction encodings, field construction, input validation, and comparisons against an independent encoder.
