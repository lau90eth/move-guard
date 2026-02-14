# 🔧 Move Guard
[![PR](https://img.shields.io/badge/PR-MystenLabs%2Fsui%2325470-blue)](https://github.com/MystenLabs/sui/pull/25470)

[![Rust](https://img.shields.io/badge/rust-1.75%2B-orange.svg)](https://www.rust-lang.org)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![SUI](https://img.shields.io/badge/SUI-bug%20fix-success.svg)](https://github.com/MystenLabs/sui/issues/18284)

Enhanced Move compiler tools with fix for [SUI GitHub Issue #18284](https://github.com/MystenLabs/sui/issues/18284).

## 🐛 The Bug

The Move compiler did not expose diagnostic information after intermediate compilation passes like `PASS_TYPING`, making it impossible for developers to get type-checking errors without running the full compilation.

### Before (Broken)
```rust
let stepped = compiler.run::<PASS_TYPING>()?;
// ❌ No way to access diagnostics here!
After (Fixed)
rust
Copy
let stepped = compiler.run::<PASS_TYPING>()?;
let (stepped, diags) = stepped.take_diagnostics(); // ✅ Works!
🚀 Installation
bash
Copy
git clone https://github.com/yourusername/move-guard.git
cd move-guard/move-guard
cargo build --release
📖 Usage
bash
Copy
# Check a Move file
./target/release/move-guard your-file.move

# With verbose output
./target/release/move-guard your-file.move --verbose
🔧 The Fix
Two changes were made to the Move compiler:
CompilationEnv.take_intermediate_diags() - New method to extract diagnostics at any point
SteppedCompiler.take_diagnostics() - Public API for accessing diagnostics after any pass
See sui-pr-patch/fix-18284.patch for the complete patch.
🤝 Contributing
This fix is being submitted to MystenLabs as a PR. This repository serves as:
A working implementation you can use today
A reference for the fix
A tool for the Move/SUI developer community
📜 License
Apache 2.0 - Same as the Move compiler.
