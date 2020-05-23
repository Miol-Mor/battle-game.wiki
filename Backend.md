Backend is written in the rust [actix](https://actix.rs/) framework

# How to run?
Follow [this guide](https://actix.rs/docs/installation/) to install required version of rust 

Run backend in test mode:

`cargo run --manifest-path backend/Cargo.toml`

Run backend in release mode:

`cargo run --manifest-path backend/Cargo.toml --release`

# How to test
## Unit tests
Run tests via command

`cargo test --manifest-path backend/Cargo.toml`

## Manually
Test it manually with websocket client. [This one](https://chrome.google.com/webstore/detail/simple-websocket-client/pfdhoblngboilpfeibdedpjgfnlcodoo?hl=en) for example

You have to connect to `ws://localhost:8088/ws/`

# API
### GET: /ws/
Connect you to echo websocket that returns everything you pass to it