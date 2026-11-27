# hzQR type catalogue

Trained compression dictionaries and schemas for **1000 document types**
in five languages, used by [hzQR](https://hzqr.nattviken.com) to pack JSON into
a single QR code.

This repository contains **only the artifacts a decoder needs**. It exists so
that a printed QR code stays decodable independently of any one server: point a
decoder here and it can unpack a catalogue payload forever, with no account and
no API key.

## What is here

    profiles/index.json          every profile: id, type, measurements, match signature
    profiles/<ID>/profile.json   codec, schema, dictionary versions
    profiles/<ID>/dict-v1.bin    the dictionary itself

| | |
|---|---|
| Types | 1000 (25 families × 8 subtypes × 5 languages) |
| Languages | Swedish, English, German, French, Spanish |
| Dictionaries | 8.9 MB total — median 8.3 kB, max 19.5 kB each |
| Whole repository | ~12 MB |
| A decoder downloading one profile | typically **under 20 kB** |

Families: catalog, certificate, checklist, contact, contract, credential, form, inventory, invoice, log, manual, menu, payment, prescription, product, program, receipt, recipe, report, route, schedule, shipping, telemetry, ticket, warranty.

## Getting the whole catalogue in one request

    curl -LO https://raw.githubusercontent.com/hugowikstrom/hzqr-catalog/main/catalog.tar.gz
    tar xzf catalog.tar.gz          # -> profiles/

`catalog.tar.gz` (2.8 MB) is every profile and every dictionary. A decoder
that unpacks it once can decode any catalogue payload offline, forever, with
no further network access. `catalog.tar.gz.sha256` carries its checksum.

The JSON vocabulary is English throughout: a profile has `base`, `codec`,
`schema`, `dictVersion` and `dictionaries`, and a schema is
`{"fields": [{"name": …, "type": …}]}` with types `const`, `int`, `number`,
`string`, `bool`, `enum`, `datetimeMin`, `decimal2`, `pattern`, `object`,
`array`.

The hzQR clients do this for you:

    hzqr-cli bundle            # C++
    python3 hzqr.py bundle     # Python

## Using one profile at a time

A decoder needs one profile, not the catalogue. Given a payload
`HZ1:RB<ID>:…`, fetch:

    https://raw.githubusercontent.com/hugowikstrom/hzqr-catalog/main/profiles/<ID>/profile.json
    https://raw.githubusercontent.com/hugowikstrom/hzqr-catalog/main/profiles/<ID>/dict-v1.bin

`profile.json` names the codec (`B` = brotli, `Z` = zstd), the declarative
schema if the type has one, and which dictionary versions exist. Decode by
Base45-decoding the payload body, decompressing it with the dictionary as a raw
shared dictionary, and applying the schema in reverse.

**Dictionary versions are immutable.** A payload carries the version it was
packed with (`HZ1:RB<ID>.2:…`; absent means version 1), and old versions are
never deleted or edited — a brotli raw dictionary is an LZ prefix, so changing
one would shift every back-reference and break codes already in print.

## How much does a profile help?

Measured on documents the dictionaries have never seen: a matching catalogue
profile produces a payload around **55 %** the size of plain brotli on
synthetic data of the same type, and around **75 %** on genuinely real-world
text. The gap is real and worth knowing: synthetic measurements share a bounded
vocabulary with the training samples, real prose does not. Short, structured
documents (tickets, receipts, timetables) gain most; long prose (contracts,
reports) gains least.

Pick the profile whose type and **language** match your document. Language
matters more than anything else — a Swedish-trained dictionary gives about half
its discount on English text.

## Provenance and licence

Every dictionary was trained on synthetic, fictional documents generated for
this purpose. No third-party data, no personal data, nothing copied from real
businesses or people.

Released under [CC0 1.0](LICENSE) — public domain dedication. Use them for
anything, no attribution required.

The encoder, server and decoder implementations live in a separate, private
repository.
