# MaL Fabric

MaL Fabric defines deterministic canonical static semantics and governed
admission for a MaL-native software-FPGA fabric.

The current public release is **v0.2.0 — Governed Fabric Admission**.

- [GitHub Release v0.2.0](https://github.com/MetaCortex-Dynamics/mal-fabric/releases/tag/v0.2.0)
- [Software version DOI: 10.5281/zenodo.22711890](https://doi.org/10.5281/zenodo.22711890)
- [Software concept DOI: 10.5281/zenodo.22678127](https://doi.org/10.5281/zenodo.22678127)
- [Companion paper DOI: 10.5281/zenodo.22677712](https://doi.org/10.5281/zenodo.22677712)

## What is established

### V3.1 — canonical static fabric

V3.1 establishes a canonical geometric program object, dual text/visual
projection, operator-derived interfaces, coordinate-free semantic placement,
operator-coherent joins, derived TRIAD transitions, deterministic
normalization, and content-addressed routing.

### V3.2 — governed static admission

V3.2 imports V3.1 unchanged and adds:

- a total admission pipeline over canonical `FabricEdit` values;
- directed TRIAD-crossing governance laws;
- pairwise witness and structural placement metrics using Q32.32;
- evidence-preserving and structural repair fibers;
- extended design-rule checks;
- lifecycle and terminal-verdict composition;
- deterministic vector receipts; and
- a scoped post-parse nonexpansiveness proof.

## Conformance

| Layer | Vectors | Evidence replay |
|---|---:|---:|
| V3.1 static kernel | 25/25 | 26/26 byte-identical |
| V3.2 admission kernel | 62/62 | 63/63 byte-identical |

The published Zenodo ZIP was independently downloaded and replayed twice. Both
layers passed, all 115 JSON artifacts parsed, and the evidence remained
byte-identical to the archive baseline and between runs.

See the [archive replay record](https://github.com/MetaCortex-Dynamics/mal-fabric/blob/main/ARCHIVE_REPLAY.md).

## Reproduce

```bash
git clone https://github.com/MetaCortex-Dynamics/mal-fabric.git
cd mal-fabric
git checkout v0.2.0

python -B static_fabric_v0_1_0/run_conformance.py \
  --output static_fabric_v0_1_0/evidence

python -B admissibility_v0_2_0/run_conformance.py \
  --output admissibility_v0_2_0/evidence
```

Expected results:

```text
V3.1 := 25/25
V3.2 := 62/62
```

## Normative and evidentiary artifacts

- [V3.1 fabric specification](https://github.com/MetaCortex-Dynamics/mal-fabric/blob/v0.2.0/FABRIC_SPEC.md)
- [V3.1 conformance vectors](https://github.com/MetaCortex-Dynamics/mal-fabric/blob/v0.2.0/FABRIC_CONFORMANCE_VECTORS.md)
- [V3.2 admission specification](https://github.com/MetaCortex-Dynamics/mal-fabric/blob/v0.2.0/FABRIC_ADMISSION_PIPELINE_SPEC.md)
- [V3.2 reference admission kernel](https://github.com/MetaCortex-Dynamics/mal-fabric/blob/v0.2.0/admissibility_v0_2_0/admission_kernel.py)
- [V3.2 nonexpansiveness proof](https://github.com/MetaCortex-Dynamics/mal-fabric/blob/v0.2.0/admissibility_v0_2_0/PROOF_ADM_3_NONEXP.md)
- [V3.2 promotion record](https://github.com/MetaCortex-Dynamics/mal-fabric/blob/v0.2.0/admissibility_v0_2_0/PROMOTION_RECORD.md)
- [Publication provenance](https://github.com/MetaCortex-Dynamics/mal-fabric/blob/v0.2.0/PUBLICATION_PROVENANCE.md)

The filtered public carrier is cryptographically bound to upstream promotion
commit `a593b595f674746a532bcd3e2de52bdf1cef9e68` without exposing unrelated
private repository history.

## Scope boundary

Version 0.2.0 proves static fabric determinism and governed static admission.
It does **not** prove synchronous payload execution, global quiescence,
`HOST_ORDER_ERASURE`, a `WHEN` execution overlay, program-counter semantics,
or a fetch/decode/execute loop. Those belong exclusively to V3.3.

## License and citation

MaL Fabric is licensed under
[Apache License 2.0](https://github.com/MetaCortex-Dynamics/mal-fabric/blob/v0.2.0/LICENSE).
Citation metadata is available in
[`CITATION.cff`](https://github.com/MetaCortex-Dynamics/mal-fabric/blob/main/CITATION.cff).
