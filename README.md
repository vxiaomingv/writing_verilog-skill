# writing_verilog Skill

A Codex skill for writing clean, readable, and synthesizable Verilog RTL.

This skill defines a strict Verilog coding style guide for RTL generation and modification. It emphasizes
synthesizable code, consistent naming, active-low asynchronous reset patterns, explicit numeric literals, clean FSM
structure, and inline module documentation.

## What It Covers

- Synthesizable Verilog RTL by default
- Lower-case signal and module naming
- Upper-case constants and parameters
- Standard signal suffixes and block prefixes
- 4-space indentation and aligned declarations
- Explicit-width numeric literals
- Mandatory `UDLY` parameter and `<= #UDLY` non-blocking assignments
- Active-low asynchronous reset style
- 3-segment FSM coding structure
- `//!` inline documentation for modules, ports, and parameters

## Installation

Place the skill file in your Codex skills directory:

```bash
mkdir -p ~/.codex/skills/writing_verilog
curl -L https://raw.githubusercontent.com/vxiaomingv/writing_verilog-skill/main/SKILL.md \
  -o ~/.codex/skills/writing_verilog/SKILL.md
```

Or manually create:

```text
~/.codex/skills/writing_verilog/SKILL.md
```

## Usage

This skill is triggered when writing or modifying Verilog `.v` files.

Example request:

```text
Write a synthesizable Verilog FIFO module.
```

Codex should then follow the style rules defined in `SKILL.md`.

## Repository Contents

```text
.
├── README.md
└── SKILL.md
```

## License

No license has been specified yet.
