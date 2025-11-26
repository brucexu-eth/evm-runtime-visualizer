# Project: EVM Runtime Visualizer

## 📖 Project Overview

The **EVM Runtime Visualizer** is a web-based educational and debugging tool designed to demystify the Ethereum Virtual Machine (EVM). It allows users to compile Solidity code in the browser and visualize the low-level execution details (Stack, Memory, Storage) alongside the high-level source code.

## 🏗 Technical Architecture (Planned)

- **Frontend Framework:** React 18 + TypeScript (Vite recommended for scaffolding).
- **Language:** TypeScript (Strict mode essential for bytecode handling).
- **Core Libraries:**
  - `@ethereumjs/vm` & `@ethereumjs/common`: For in-browser EVM emulation.
  - `solc` (solc-js): For in-browser Solidity compilation (Web Worker execution).
  - `@monaco-editor/react`: For the code editor interface.
  - `zustand`: For state management (execution traces, snapshots).
- **UI/UX:**
  - Three-column layout: Editor | Internals (Stack/Memory) | Execution Control.
  - Bidirectional mapping between Source Code and Opcodes.

## 🚦 Current Status

- **Phase:** Initialization / Planning.
- **Existing Artifacts:** `README.md` (Product Requirements & Roadmap).
- **Missing:** Project scaffolding (`package.json`, `tsconfig.json`, source code).

## 🛠 Development Roadmap

1.  **Scaffold Project:** Initialize with Vite (React + TS).
2.  **Core Engine:** Implement `solc-js` worker and `@ethereumjs/vm` setup.
3.  **UI Implementation:** Build the 3-column layout and interactive components.
4.  **Integration:** Connect the EVM execution loop to the UI via Zustand stores.

## 📝 Conventions (Recommended)

- **Package Manager:** `pnpm`.
- **Styling:** Tailwind CSS or CSS Modules (TBD).
- **Linting:** ESLint + Prettier.
- **Testing:** Vitest (for unit logic) + React Testing Library.
