Backend is written in the rust [rocket](https://rocket.rs/) framework

# How to run?
To run backend you need nightly version of rust. You can follow _Installing Rust_ paragraph of [this guide](https://rocket.rs/v0.4/guide/getting-started/#installing-rust) to configure it

Run backend in test mode:

`cargo run --manifest-path backend/Cargo.toml`

Run backend in release mode:

`cargo run --manifest-path backend/Cargo.toml --release`

# How to test
Run tests via command

`cargo test --manifest-path backend/Cargo.toml`

# API
### GET: /connect
Returns reference to Stanley Kubrick