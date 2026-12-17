# Changelog

## 1.12.5 – 2026-12-17

First release in this repository: the schema of release 1.12.5 for clients of the Catan C1 controller and the SPE IO
modules.

- `shared.proto`, `ui.proto`, `uoi.proto`, `dor.proto`, `sys.proto`, `dali.proto` (the DALI interface, still under
  development) and `nanopb.proto`.
- Two-point calibration and characteristic curve of the analog channels: `two_point_calibration` and
  `characteristic_curve` in the configuration request and response of UI (fields 8 and 9) and UOI (fields 11 and 12).
- Compared with the files delivered with the device firmware: the file-level options (`go_package`, `java_*`) are
  removed and the comments edited for wording; `nanopb.proto` is marked as an altered copy
  ([THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)).
