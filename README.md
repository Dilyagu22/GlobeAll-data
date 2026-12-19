# GlobeAll camera catalogue

Generated data only. No source code lives here: the application and the pipeline that build this are private.

The current figures (when the catalogue was built, how many cameras it holds, how many carry a description) are in
the summary that every build writes when it publishes: [`index.md`](index.md), and the same summary machine-readable in
[`index.json`](index.json). This page carries no figures, so it cannot go out of date.

## Files

| file | what it is |
|---|---|
| `catalogue.json` | every camera, its rights record, and its computed description |
| `ATTRIBUTION.md` | the source, licence basis and credit line for every camera row |
| `index.md` | the current summary, rewritten by every build |
| `index.json` | the same summary, machine-readable |
| `terrain/coarse/` | the coarse elevation tier the app reads, with its own `ATTRIBUTION.md` |
| `README.md` | this page |

## Descriptions

Descriptions are computed from a camera's position, and from its view where the camera's operator states it, against a
public gazetteer, then written from those computed facts. Nothing is derived from the camera image. A camera is
described only if it scores at or above the threshold recorded in `index.json`; below it, the camera gets its label and
nothing else.

## Rights

Every row carries the licence it is published under, the terms URL, and the exact credit string its operator asks for.
See `ATTRIBUTION.md`.

## Why this repository is public

GitHub Pages serves it for free without a payment card. It receives generated files and never any source.
