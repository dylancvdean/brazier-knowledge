# brazier-knowledge

Builds the offline knowledge packs that [Brazier](https://github.com/dylancvdean/brazier)
installs, and the registry directory they are served from.

`brazier-pack` turns upstream data (GeoNames, RFCs, Wikidata, delimited tables,
JSON Lines documents) into SQLite packs, compresses them, and writes the
registry index. It never downloads anything and its output is byte-identical
for the same inputs, so a worker fetches the sources and runs:

```sh
brazier-pack build geonames --input ./geonames --out ./built --version 2026.10 --snapshot 2026-10-01
brazier-pack publish ./built/geonames.bkp --out ./site
brazier-pack index ./site --generated-at 2026-10-02T00:00:00Z
```

- [docs/builder.md](docs/builder.md): commands, sources, partitions, adding an adapter
- [docs/roadmap-status.md](docs/roadmap-status.md): which sources are covered, sizes and licences checked
- [Pack format](https://github.com/dylancvdean/brazier/blob/master/docs/knowledge/pack-spec.md)

The pack format and registry types come from Brazier's `brazier-knowledge`
crate, pinned in `Cargo.toml` to a Brazier release tag. Raise the tag when the
format changes.

Packs are off by default in Brazier; a host enables them with
`BRAZIER_KNOWLEDGE_PACKS` and points at a registry with
`BRAZIER_KNOWLEDGE_REGISTRY`.

## Development

```sh
cargo fmt --all --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
```
