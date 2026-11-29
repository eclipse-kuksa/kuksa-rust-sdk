# Vendored protobuf definitions

The `kuksa-proto` submodule no longer contains the deprecated
`sdv.databroker.v1` API (dropped upstream in
[kuksa-proto commit 38ea435](https://github.com/eclipse-kuksa/kuksa-proto/commit/38ea4355c712e2ab6e9bd8964ea25c63f528e58f)),
but this SDK still supports it.

Therefore `sdv/databroker/v1/` is a frozen copy taken from
`kuksa-proto` at commit `5d7b2096c7351b51dfde2ffdd60d54a447622091`.
Do not edit these files; they should only be removed once support for
`sdv.databroker.v1` is dropped from the SDK.
