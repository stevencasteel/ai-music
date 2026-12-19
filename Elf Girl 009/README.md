# Elf Girl 009

All **1,174** stereo clips extracted directly from `Elf Girl 009 - Thursday 736PM.aup3` (48 kHz, 32-bit float stereo), ordered chronologically (`0001`–`1174`) with timeline timestamps in both filenames and VorbisComment metadata, plus [manifest.tsv](manifest.tsv) indexing every clip.

## Naming & Metadata

- **Filename format**: `{NNNN} - {H}h{MM}m{SS}s - {Clip Name}.opus`
- **VorbisComment tags**: `title`, `track`, `album`, `artist`, `genre` (full YouTube chapter category), `grouping` (short chapter name), `TIMESTAMP`, `TIMESTAMP_SECONDS`, `SOURCE_URL` (direct YouTube timestamp link), `PROMPT` (extracted from `[...]` when present), and `comment`.

## Encoding Settings

- **Source**: 32-bit floating-point stereo PCM (48 kHz, native Audacity `sampleblocks` with exact `trimLeft`/`trimRight` boundaries; no normalization, EQ, compression, fades, or resampling)
- **Codec**: Opus (`libopus`)
- **Bitrate**: 128 kbps VBR (`-b:a 128k -vbr on`)
- **Complexity**: 10 (`-compression_level 10`)

## Verification & Size

| Metric | Value |
|---|---|
| Total clips | 1,174 |
| Sample-count mismatches | **0** (100% exact sample match on decode) |
| Equivalent 32-bit float WAV size | 8.45 GiB (9.07 GB) |
| Compressed Opus size | 380.0 MiB (398.5 MB) |
| Reduction | **95.61%** (22.76:1) |
