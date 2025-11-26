# EVM Runtime Visualizer (Pro)

## 📖 Overview

**EVM Runtime Visualizer** is a web-based educational and debugging tool designed to demystify the Ethereum Virtual Machine (EVM). It allows users to write custom Solidity code and execute it directly in the browser.

The core value of this tool lies in its ability to visualize the low-level details of the EVM—**Stack, Memory, Storage, and Calldata**—changing dynamically with every line of code. By providing a bidirectional mapping between high-level Solidity source code and low-level Opcodes, it helps developers deeply understand how smart contracts are executed, stored, and managed by the EVM.

## ✨ Key Features

### 1. Interactive IDE-Style Interface

- **Solidity Editor:** Integrated Monaco Editor (VS Code core) with syntax highlighting.
- **Real-time Highlighting:** As the EVM executes, the corresponding Solidity code line is highlighted.
- **In-Browser Compilation:** Compile and deploy single-file contracts instantly using `solc-js`.

### 2. Deep EVM Introspection (The "Internals" View)

Visualize the internal state of the EVM in real-time:

- **Stack:** Vertical list showing the current stack depth and 32-byte (Hex) values with change animations.
- **Memory:** Linear or grid view of active memory, displaying the Free Memory Pointer (`0x40`).
- **Storage:** Key-Value list of contract storage slots, capable of resolving variable names via AST.
- **Calldata:** Raw transaction input data with Function Selector highlighting.

### 3. Execution Control & Time Travel

- **Playback Controls:** Step Over/Into, Play/Pause, and Reset execution.
- **Scrubber:** Drag a slider to instantly rewind or fast-forward the transaction state.
- **Opcode Stream:** View the stream of assembly instructions (`PUSH1`, `MSTORE`, `SSTORE`, etc.) with the current instruction centered and highlighted.

### 4. Advanced Source Mapping

- **Bidirectional Mapping:** Links the Program Counter (PC) and Opcode directly to the specific range of characters in the Solidity source code.
- **Visual Feedback:** See exactly which Solidity statement generated the specific EVM instructions being executed.

## 🛠 Technical Architecture

### Tech Stack

- **Frontend:** React 18 + TypeScript (Strict typing for bytecode handling).
- **Editor:** `@monaco-editor/react`.
- **Compiler:** `solc` (Web Worker wrapper for `solc-js`).
- **EVM Core:** `@ethereumjs/vm` and `@ethereumjs/common` for accurate in-browser emulation.
- **State Management:** `Zustand` for handling the execution trace and snapshots.

### Data Flow

1. **Input:** User inputs Solidity code.
2. **Compilation:** Code is sent to a Web Worker running `solc` to generate Bytecode, ABI, AST, and Source Maps.
3. **Emulation:** `@ethereumjs/vm` deploys the bytecode and simulates a transaction.
4. **Tracing:** The VM's `step` event hooks record the PC, Stack, Memory, and Storage at every instruction.
5. **Mapping:** The application maps the current execution step back to the source code line using the Source Map artifacts.

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- pnpm

### Installation

_(Pending project initialization)_

```bash
# Clone the repository
git clone https://github.com/your-username/evm-runtime-visualizer.git

# Install dependencies
npm install

# Start the development server
npm run dev
```

## 📅 Roadmap

- [ ] **Phase 1: Core Engine:** Setup React, integrate `solc-js`, and basic EVM execution.
- [ ] **Phase 2: Visualization:** Build Stack, Memory, and Storage UI components.
- [ ] **Phase 3: Mapping:** Implement robust Source Map <-> Opcode highlighting.
- [ ] **Phase 4: Polish:** Add step controls, improved animations, and example contracts.

---

_Built for Ethereum developers, by Ethereum developers._
