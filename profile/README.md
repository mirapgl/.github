<img src="https://raw.githubusercontent.com/mirapgl/.github/main/mirapgl-banner.png" alt="MiraPGL" width="100%">
# MiraPGL

**Open-source, safety-first programming language (`.mj`) for robotics, AI agents, and IoT.**

[Website](https://mirapgl.com) · [Source Repository](https://github.com/garuda9/MiraPGL) · [PyPI](https://pypi.org/project/mirapgl/) · [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=mirapgl-lang.mirapgl-lang) · [Latest Release](https://github.com/garuda9/MiraPGL/releases/tag/v1.1.0)

## Quick Start

```bash
pip install mirapgl
mirapgl check your_app.mj
```

## Key Safety Features
- **5D Dimensional Units:** Catch meter/second/watt mismatches before runtime.
- **Interval Uncertainty (`+-`):** Propagate sensor error bounds automatically.
- **Non-Catchable Budgets:** Enforce hard step and energy limits.
- **Fault-Tolerant State (TMR):** Triple modular redundancy with auto-heal voting.
- **Runtime Contracts (`require` / `ensure`):** Verify invariants at boundaries.
- **Multi-Backend Execution:** Tree-walk interpreter, bytecode VM, and Rust AOT compilation.

## Contact & Governance
- **Code bugs, compiler/VM/AOT issues & security reports:** `bugs@mirapgl.com`
- **Public issue tracker:** [GitHub Issues](https://github.com/garuda9/MiraPGL/issues)
- **General inquiries & maintainer contact:** `admin@mirapgl.com`
- **License:** MIT

Every release ships with `SHA256SUMS.txt` integrity checksums and public benchmark/audit reports.
