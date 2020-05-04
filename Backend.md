Backend is written in the rust [rocket](https://rocket.rs/) framework

# How to run?
To run backend you need nightly version of rust. You can follow _Installing Rust_ paragraph of [this guide](https://rocket.rs/v0.4/guide/getting-started/#installing-rust) to configure it

Run backend in test mode:

`cargo run --manifest-path backend/Cargo.toml`

Run backend in release mode:

`cargo run --manifest-path backend/Cargo.toml --release`

### What you will see
If you open in browser http://localhost:8000 you will see 404 error.<br>
But if you open http://localhost:8000/connect you will see "I'm sorry Dave, I'm afraid I can't do that".

# How to test
Run tests via command

`cargo test --manifest-path backend/Cargo.toml`

# API
### GET: /connect
Returns reference to Stanley Kubrick