# Neural Kernel v2 (NEURAL_K_25)

A revolutionary AI-powered CPU emulator that uses large language models to intelligently debug and fix code in real-time.

## Overview

**Neural Kernel v2** is an experimental architecture that treats software debugging as a hardware-like execution cycle. Instead of traditional error handling, it boots with intentionally broken code and uses a neural LLM to analyze failures, propose fixes, and execute corrections in a loop—just like a real CPU running fetch-decode-execute cycles.

```
┌─────────────────────────────────────────┐
│   NEURAL_K_25_ADVANCED ARCHITECTURE     │
├─────────────────────────────────────────┤
│ 1. FETCH:  Execute app.py, capture ALU  │
│ 2. DECODE: LLM analyzes the fault       │
│ 3. EXECUTE: Write patched code to disk  │
│ 4. WRITEBACK: Update register state     │
└─────────────────────────────────────────┘
```

## Key Features

- **Cognitive CPU Cycle**: Fetch, neural decode, execute, and writeback—powered by LLMs
- **Autonomous Debugging**: The system "thinks" about code errors and generates patches automatically
- **Harvard Architecture**: Separate instruction and data memory banks
- **Register File**: 16-bit virtual registers (PC, R0, R1, R2) + FLAGS
- **Direct Memory Access (DMA)**: Peripheral-based disk operations for code patching
- **Kernel Panic Handling**: Graceful degradation with registry increment on errors
- **Hardware State Visualization**: Real-time register dumps and memory snapshots

## Architecture Components

### Core Registers
- **PC** (Program Counter): Tracks the kernel cycle number
- **R0, R1, R2**: General-purpose registers storing intermediate values
- **FLAGS**: Halt and interrupt signals

### Memory Map
- `0x00`: System Status
- `0x01`: ALU Output Buffer
- `0x02`: Telemetry Stack

### Peripherals
- **EXEC_ALU**: Executes `app.py` and captures output/errors
- **DMA_WRITE**: Writes patched code back to disk

## Setup

### Prerequisites
- Python 3.14+
- [Ollama](https://ollama.ai/) installed and running locally
- A compatible LLM model (default: `kimi-k2.5:cloud`)

### Installation

1. Clone or download the project
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Ensure Ollama is running with the specified model available:
   ```bash
   ollama pull kimi-k2.5:cloud
   ollama serve
   ```

## Usage

Run the neural kernel:

```bash
python main.py
```

### What Happens

1. **Boot Sector**: `app.py` is written with intentionally broken code (math error in the `area()` function)
2. **Kernel Loop**: For up to 10 cycles:
   - Executes the current code via ALU
   - Captures the output/error
   - Sends to LLM for analysis and patch generation
   - Writes the patched code back to disk
   - Updates internal registers and memory state
3. **Shutdown**: Halts when `FLAGS['HALT']` is set or max cycles reached

### Example Output

```
--- INITIALIZING NEURAL_K_25 ARCHITECTURE ---

[ CLOCK CYCLE: 0 ]========================================
 BUS_REQ -> ALU: ALU_FAULT: TypeError: unsupported operand type(s) for ** or pow(): 'int' and 'str'...
 THOUGHT: The exponent must be an integer, not a string...
 REGISTER DUMP: R0:PATCHED | R1:1 | R2:0
 RAM STATE: {'0x01': 'FIXED', '0x02': 'EMPTY'}

[ CLOCK CYCLE: 1 ]========================================
 BUS_REQ -> ALU: ALU_RET: 78.5
 [!] TARGET STATE REACHED. EMITTING HALT SIGNAL.

--- CPU HALTED. SYSTEM SHUTDOWN. ---
```

## Project Structure

```
neural_kernel_v2/
├── main.py              # Main kernel execution loop
├── peripherals.py       # ALU & DMA peripheral definitions
├── prompts.py           # System ISA and LLM instructions
├── app.py              # Generated/patched code (runtime)
├── requirements.txt     # Python dependencies
├── pyproject.toml       # Project metadata
└── README.md           # This file
```

## How the Neural Decode Works

The kernel sends the LLM a carefully structured prompt containing:
- **ALU_STATUS**: Current execution output or error
- **REG_FILE**: Register state
- **RAM_BANK**: Memory state

The LLM responds with JSON containing:
```json
{
  "thought": "Analysis of the problem",
  "registers": {"PC": 1, "R0": "status", "R1": 0, "R2": 0, "FLAGS": {"HALT": false}},
  "memory": {"0x01": "new_value"},
  "patch": "corrected_python_code"
}
```

The patch is then written to disk via DMA, and the next cycle executes the updated code.

## Configuration

To modify the behavior, edit:
- **main.py**: Change initial broken code, register values, cycle limits
- **prompts.py**: Adjust the system ISA and LLM instructions
- **peripherals.py**: Change timeout, execution method, or add new syscalls

### LLM Model

Change the model in `main.py` line:
```python
response = ollama.chat(
    model='your-model-name:tag',  # ← Change here
    ...
)
```

## Limitations & Notes

- **Single-threaded**: Sequential kernel cycles only
- **Deterministic Patching**: LLM responses may vary; not guaranteed to converge
- **Storage**: Every cycle writes to disk, consider performance implications
- **Error Handling**: Kernel panic increments PC and continues (graceful degradation)

## Future Enhancements

- [ ] Multi-threaded execution (parallel ALU operations)
- [ ] Persistent state snapshots for recovery
- [ ] Custom syscall handlers
- [ ] Memory protection and privilege levels
- [ ] Interrupt handling (INTR flag integration)
- [ ] Branch prediction and instruction prefetching

## License

This is an experimental educational project. Use at your own risk!

---

**Neural Kernel v2** brings cognitive computing to low-level architecture simulation. Creative, bold, and delightfully chaotic. 🧠⚡
