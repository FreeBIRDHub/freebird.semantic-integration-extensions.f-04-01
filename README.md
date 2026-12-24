# freebird.semantic-integration-extensions.f-04-01

SM Cubes 2.0 module in the v1.3.0 publication.

Repository: https://github.com/FreeBIRDHub/freebird.semantic-integration-extensions.f-04-01

Import `prototype_repo_manifest.json` using the standard module repository workflow.

The manifest declares this module and its immediate dependencies at the coordinated release tag.

## What this module is for

F 04.01 and F 05.01 report the same EBA product breakdown, `EBA_qAFF`, but their ECB output layers carry it on different FreeBIRD variables. `freebird.semantic-integrations.shared` maps `EBA_qAFF` onto `INSTRMNT_TYP_PRDCT`, which is what F 05.01's output layer reports on. F 04.01's output layer reports on `TYP_FNNCL_ASST_INSTRMNT_ANNX_V` instead and has no structure item for `INSTRMNT_TYP_PRDCT`, so the shared mapping lands on a variable its cube does not carry.

This module supplies `USER_EBA_qAFF_ANNX_V`: the shared mapping with the FreeBIRD side of its pairs read on `TYP_FNNCL_ASST_INSTRMNT_ANNX_V`. Both variables are in domain `TYP_INSTRMNT`, so each pair keeps its shared member and no pair is invented here. Since v1.0.1 it keeps five of the shared mapping's twelve pairs, to the reference members `TYP_INSTRMNT_147`, `TYP_INSTRMNT_1114`, `TYP_INSTRMNT_1115`, `TYP_INSTRMNT_1116` and `TYP_INSTRMNT_T2`; the last is what F 04.01's row 0190 (`eba_qFI_qx2149`) maps to.

It also carries all nine of F 04.01's `mapping_to_cube` assignments rather than the amended one alone. A release pins modules whole, so there is no way to pin `freebird.semantic-integrations.f-04-01` and drop its superseded `USER_EBA_qAFF` row. Eight rows are that module's own, unchanged apart from their ID; the ninth names `USER_EBA_qAFF_ANNX_V`. Every other `MAPPING_ID` resolves in `freebird.semantic-integrations.shared`.

F 05.01 is unaffected and keeps the shared mapping.

Module content versions are preserved separately from the publication tag. `PUBLICATION_PROVENANCE.json` records payload checksums and original module metadata checksums.

## Renamed in v1.1.0

Published up to v1.0.1 as `freebird.semantic-integration-extensions.f-04-01-ecb`. The -ecb modules it complemented now carry the plain names, so it drops the suffix too.
