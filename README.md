# db-wayfind

Offline geographic datasets for WayFind.

## WayFind Light — Overture, SQLite schema 2

32,786,466 places. 237 country packages, including ZZ for unassigned countries.

- [Country catalog](https://github.com/swer4324/db-wayfind/releases/download/overture-2026-11-18.0-lite-2026-12-16/catalog.json)
- [Global package metadata](https://github.com/swer4324/db-wayfind/releases/download/overture-2026-11-18.0-lite-2026-12-16/global.json)
- [Checksums](https://github.com/swer4324/db-wayfind/releases/download/overture-2026-11-18.0-lite-2026-12-16/SHA256SUMS)
- [Attribution](https://github.com/swer4324/db-wayfind/releases/download/overture-2026-11-18.0-lite-2026-12-16/ATTRIBUTION.txt)
- [Licenses](https://github.com/swer4324/db-wayfind/releases/download/overture-2026-11-18.0-lite-2026-12-16/LICENSES.txt)

Country archives are independent gzip-compressed SQLite databases. The global archive is split into four binary pieces: concatenate them in offset order before decompressing. Verify part, archive and database sizes and SHA-256 hashes before installation. Preserve 64-bit place identifiers and show source attribution.

These files contain public geographic data; they contain no app user data.

[Versioned release](https://github.com/swer4324/db-wayfind/releases/tag/overture-2026-11-18.0-lite-2026-12-16)
