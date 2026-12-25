<!-- Status: current. Last verified: 2026-12-25 against main 2b0d5b8 (classification, links and repo-side claims; live PyPI, crates.io and Pages state not rechecked). Owner: release runbook. Expiry: recheck on every release; examples use a placeholder so they cannot go stale. Index: AGENTS.md, Docs section. -->

# Releasing

Two packages, one version. The version lives in `pyproject.toml`,
`rust/Cargo.toml` (`[workspace.package]`) and `src/exoself/cli.py`
(`VERSION`), and the MCP server reports `cli.VERSION` rather than keeping its
own copy. `tests/test_exoself.py::test_one_version_everywhere` fails if the
three disagree, so bump them together and run `pytest`.

## Before anything

The gates in `AGENTS.md` ("Definition of done") must be green, and
`./tools/build_site.sh` must have been run if the derivation, the registry
or the wasm crate changed, and the regenerated `docs/vectors.json` copy
committed. The wasm itself is gitignored; the site workflow rebuilds and
attests it for Pages.

    cargo test --manifest-path rust/Cargo.toml
    pytest
    python3 tools/parity.py
    python3 tools/mcp_selftest.py
    cargo fmt --all --manifest-path rust/Cargo.toml --check
    (cd rust && cargo clippy --all-targets)

## crates.io

Order matters: the CLI depends on the core, so the core goes first.

    cargo publish --manifest-path rust/Cargo.toml -p exoself-core
    cargo publish --manifest-path rust/Cargo.toml -p exoself

`exoself-wasm` is `publish = false` on purpose: it is the page's build
artefact, not a library.

Check the core package without publishing, and check that the tarball actually
compiles (it will not if anything is `include_str!`ed from outside the crate):

    cargo publish --manifest-path rust/Cargo.toml -p exoself-core --dry-run

The CLI cannot be dry-run until the core is on the registry, because it depends
on the published version. That is why the order above is not negotiable.

## PyPI

    python3 -m build
    python3 -m twine upload dist/exoself-<version>*

The wheel must contain `exoself/registry/core-0.1.json`, `core-0.2.json`,
`core-0.3.json`, `py.typed` and the licence. Check before uploading:

    python3 -c "import zipfile,glob; print(zipfile.ZipFile(glob.glob('dist/*.whl')[0]).namelist())"

## GitHub

    git tag -a v<version> -m "exoself <version>"
    git push origin v<version>
    gh release create v<version> --title "exoself <version>" --notes-file <notes>

The release notes are the "what changed" table at the top of `AGENTS.md`, not a
fresh summary.

## Do not

- Publish a version whose `spec/vectors.json` is not the one in the tag. The
  vectors are what other implementations are judged by.
- Publish with a dirty tree, or with `docs/` behind `spec/`.
- Announce a measurement as replication when it is the same protocol at the
  same model size.
