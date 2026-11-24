This directory is a trimmed copy of `object` 0.39.1 by the gimli-rs developers,
licensed Apache-2.0 OR MIT (LICENSE-APACHE, LICENSE-MIT here are upstream's).
Edits: build.rs dropped (`core_error` cfg made unconditional in read/mod.rs and
write/mod.rs); src/{build,pe.rs,xcoff.rs}, read/{coff,pe,xcoff,wasm.rs},
write/{coff,pe.rs,xcoff.rs} deleted; write/string.rs uses a local IndexSet.
