# G6_Sources

Extracted data archive (G6 project). Public mirror of the extraction output.

## Layout

- `MANIFEST/parts.json` - every archive part: asset name, byte size, sha256, entry count
- `MANIFEST/part_NNNN.jsonl.gz` - per-part file index: `p` = path inside the archive,
  `s` = stored bytes, `sha` = sha256 of the stored bytes, `src_s` = original bytes
- `MANIFEST/splits.json` - files that were cut into `.g6partNNN` pieces (concatenate in order)
- Release `archive-v1` - the archive parts themselves (`g6_src_part_NNNN.tar.gz`)

## Restore

```sh
# verify a part
sha256sum g6_src_part_0001.tar.gz
# extract (parts are independent; each is a plain tar.gz)
tar -xzf g6_src_part_0001.tar.gz
```

A file whose name ends with `.g6partNNN` was split across parts because it was larger
than one archive entry limit. Reassemble it by concatenating the pieces in numeric order:

```sh
cat big.jsonl.g6part000 big.jsonl.g6part001 > big.jsonl
```

## Notes

- Text files had project code names normalised before packaging (see MANIFEST for the
  resulting paths). Binary payloads are stored byte-for-byte.
- Total: 653443 files, 144396000845 bytes of source data, 85 archive parts.
