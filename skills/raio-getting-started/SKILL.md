---
name: raio-getting-started
description: Set up Raio on Linux or macOS and build or diagnose a first Python or Rust Raio app. Use for Raio installation, the Quick Start sender and listener, or a first typed port connection.
---

# Get started with Raio

Use the [Raio Quick Start](https://raio-robotics.com/docs/quick-start) for the language the user chooses. In a Raio source checkout, use that revision's `docs/docs/quick-start.md`. In an existing app, check its dependency declarations and use the matching docs version.

- **Python.** Raio requires Python 3.9 or later. Install `raio-py` with `python -m pip` in the project's Python environment, import `raio`, and run the example with the same interpreter.
- **Rust.** Use a recent stable Rust toolchain. Add the `raio-rs` package with `cargo add raio-rs`, import it as `raio`, and use `cargo run` from the project directory.

Start with the Quick Start's sender and listener. The sender task publishes a string through an output port. The listener reaction reads it through an input port of the same type. Connect the ports before launching both nodes. Keep the sender finite so the example exits when the nodes finish.

Verify that the example exits successfully and prints `hello world` once. If Python cannot import `raio`, check that `python -m pip show raio-py` uses the interpreter that runs the example. If the Rust API differs from the example, check the version resolved in `Cargo.lock` before changing the code.

If the user asks to visualize the app, use the graph API for the resolved version. [Raio diagram tutorial](https://raio-robotics.com/docs/tutorial/diagram)
