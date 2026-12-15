# gen/

Copies of `builtins/gen/prelude.js` and `builtins/gen/prelude-noembed.js`, so that
djs-core builds where it stands alone (`cargo vendor`, Nix's crane, a registry), not only
in this repository. `vm/mod.rs` includes them, and `build.rs` hashes them into
`SOURCE_HASH`.

After regenerating the prelude, copy both files here; the test
`vm::gen_copies_match_builtins` fails while they differ.
