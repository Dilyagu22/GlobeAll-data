# GlobeAll camera catalogue

Generated data only. No source code lives here.

- **Built** 2026-12-31T12:28:10Z
- **Cameras** 12,723 from 12 public agencies
- **With a written description** 2,519 (20%)
- **Not yet scorable** 1,045 — British Columbia's cameras have no descriptions yet

## Files

| file | what it is |
|---|---|
| `catalogue.json` | every camera, its rights record, and its computed description |
| `ATTRIBUTION.md` | the source, licence basis and credit line for every row |
| `index.json` | this summary, machine-readable |

## What a description looks like

- **US-101 : S of SR 271 - Looking South (C030)** — Bear Pen Creek, on the right — two rivers in view.
- **US-101 : Eureka / 5th & R Street - Looking North (C034)** — Daby Island, dead ahead — two islands in view.
- **US-101 : South Of SR-299 - Looking North (C004)** — Janes Creek, right ahead, Korblex beyond.
- **US-101 : South Of US-199 - Looking South (C014)** — KPOD-FM (Crescent North), on the right, a way off, Elk Valley beyond.

Descriptions are computed from camera position and bearing against a public
gazetteer, then written from those computed facts. Nothing is derived from the
camera image.

A camera is described only if it scores at or above **0.64** on a peer-normalised
interestingness score. Below that it gets its label and nothing else — most public
cameras point at unremarkable road.

## Rights

Every row carries the licence it is published under, the terms URL, and the exact
credit string its operator asks for. See `ATTRIBUTION.md`.

Each source's credit:

- **austin**: City of Austin, Texas - data.austintexas.gov
- **caltrans**: Caltrans
- **digitraffic**: Source: Fintraffic / digitraffic.fi, license CC 4.0 BY
- **drivebc**: DriveBC.ca — Contains information licensed under the Open Government Licence – British Columbia.
- **grandlyon_criter**: Métropole de Lyon, Caméras Web Criter (data.grandlyon.com), Licence Ouverte 2.0
- **hk_td**: Source: Transport Department, Government of the Hong Kong Special Administrative Region, via DATA.GOV.HK. The Government of the Hong Kong Special Administrative Region owns the intellectual property rights in the data.
- **iowadot**: Iowa Department of Transportation
- **kytc**: Kentucky Transportation Cabinet
- **tarktee**: Source: Estonian Transport Administration (Transpordiamet), Tark Tee / Smart Road, tarktee.ee, license CC BY 4.0
- **tfl**: Powered by TfL Open Data. Contains OS data © Crown copyright and database rights 2016 and Geomni UK Map data © and database rights 2019
- **toronto**: City of Toronto — Contains information licensed under the Open Government Licence – Toronto.
- **vegvesen**: Made with data from The Norwegian Public Roads Administration. Norwegian Licence for Open Government Data (NLOD) 2.0, https://data.norge.no/nlod/en/2.0

## Why this repository is public

GitHub Pages serves it for free without a payment card. It receives generated files
and never any source: the application and the pipeline that builds this are private.
