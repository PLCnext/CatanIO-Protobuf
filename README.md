# CatanIO-Protobuf

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)
[![Web](https://img.shields.io/badge/PLCnext-Website-blue.svg)](https://www.phoenixcontact.com/plcnext)
[![Community](https://img.shields.io/badge/PLCnext-Community-blue.svg)](https://www.plcnext-community.net)
[![Store](https://img.shields.io/badge/PLCnext-Store-blue.svg)](https://www.plcnextstore.com)
[![Help](https://img.shields.io/badge/PLCnext-Help-blue.svg)](https://www.plcnext.help)
[![StoreHelp](https://img.shields.io/badge/PLCnext-Store_Help-blue.svg)](https://store.plcnext.help)
[![CatanIO](https://img.shields.io/badge/PLCnext-CatanIO-blue.svg)](https://github.com/PLCnext/CatanIO)

Protocol Buffers schema of the Phoenix Contact **Catan IO system**: the messages that the **Catan C1** controller and
the **SPE IO modules** exchange with their clients.

## What the files are for

A Catan device offers its IO channels and its system functions as CoAP resources, for example `/ui/1` for universal
input 1 or `/sys` for device information and status. The payload of every request and response is a Protocol Buffers
message (proto3) defined in these files. A client, such as a PLC program, a gateway or a Node-RED node, generates its
encoder and decoder from them or loads them at run time, and can then read values, write set values and configure
channels.

| File | Messages for |
|---|---|
| [`protobuf/shared.proto`](protobuf/shared.proto) | every resource: point status, error codes, test status, override actions, setting wrappers |
| [`protobuf/ui.proto`](protobuf/ui.proto) | universal inputs, `/ui/<channel>` |
| [`protobuf/uoi.proto`](protobuf/uoi.proto) | universal outputs/inputs, digital outputs/inputs and virtual data points: `/uoi/<channel>`, `/doi/<channel>`, `/uv/<channel>` |
| [`protobuf/dor.proto`](protobuf/dor.proto) | relay outputs, `/dor/<channel>` |
| [`protobuf/sys.proto`](protobuf/sys.proto) | the device itself, `/sys`: information, status, configuration, module search |
| [`protobuf/dali.proto`](protobuf/dali.proto) | the DALI interface, `/dali/<net>`: configuration, frames, commands, control gear and control devices (still under development) |
| [`protobuf/nanopb.proto`](protobuf/nanopb.proto) | options of the nanopb code generator (maximum sizes of strings and arrays); imported by the other files, needs `google/protobuf/descriptor.proto`, which comes with every Protocol Buffers installation |

Compared with the files delivered with the device firmware, the file-level options (`go_package`, `java_*`) are removed,
the comments are edited for wording, and the two-point calibration and characteristic curve fields of UI and UOI are
active in both the configuration request and the response ([CHANGELOG.md](CHANGELOG.md)).

## Versioning and changelog

This repository holds the versions of the schema. The version numbers follow the releases of the device schema
(1.12.5, …); every version is a Git tag with a GitHub release, and [CHANGELOG.md](CHANGELOG.md) lists what changed, so
that a client can name the schema version it was built for.

## Licence

MIT – see [LICENSE.md](LICENSE.md), © Phoenix Contact GmbH & Co. KG. `protobuf/nanopb.proto` comes from the nanopb
project (zlib licence) and is altered; its copyright and licence text are in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Security

To report a security issue, follow [SECURITY.md](SECURITY.md) (Phoenix Contact PSIRT).
