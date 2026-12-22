---
title: "[NNNN] - Native Vectors in the DirectX Backend"
params:
  authors:
    - farzonl: Farzon Lotfi
status: Under Consideration
---

## Introduction

DXIL 1.9 adds native vector support for Shader Model 6.9. This proposal covers
using that support in the LLVM DirectX backend for vector operations, storage,
and resource accesses. Earlier shader models keep their existing lowering.

## Motivation

Proposals [0009] and [0010] introduced scalarization because earlier DXIL
versions generally required it. [DXIL Vectors] lets us keep supported vectors
instead of expanding them into scalar instructions and asking drivers to
recover the original structure.

## Proposed solution

### Pass scheduling and storage

Run `DXILDataScalarization` and the generic scalarizer only for targets before
SM 6.9. Skip the passes rather than adding version checks to their individual
transformations. This preserves vector allocas, static and groupshared data,
and dynamic `extractelement` and `insertelement` operations.

Keep `DXILFlattenArrays` enabled. DXIL 1.9 still requires multidimensional arrays
to be flattened, but their vector elements should remain vectors:

```text
[2 x [3 x <8 x float>]] -> [6 x <8 x float>]
```

Flattening must handle non-power-of-two vector strides and keep component
GEP offsets intact. Keep the memory layout from [0039], including boolean
storage. Single-element vectors still need scalar representations, except
at exported library interfaces. Initialization and copies also need to work
on vector storage. None of this needs the full data-scalarization pass.

### Operations

The shared overload support is in place, with `sin` as the first user.
Other intrinsics can reuse it. For example:

```llvm
%result = call <8 x float> @dx.op.unary.v8f32(
    i32 13, <8 x float> %value)
```

We still need shared support for other result shapes: boolean vectors for
classification and scalar results for reductions. Wave operations must keep
their scalar control operands. Add `VectorReduceAnd`, `VectorReduceOr`,
and `FDot` where applicable.

Expand or scalarize unsupported operations locally, not the whole function.
Shader signatures, cbuffers, typed buffers, and textures keep their existing
component-based DXIL interfaces.

### Resource accesses

Use `RawBufferVectorLoad` and `RawBufferVectorStore` for supported raw and
structured buffer accesses. Vector loads return `{ <N x T>, i32 }`, containing
the value and resource-access status. Introduce that DXIL representation during
op lowering, keeping the existing LLVM resource interface described in [0007].

Stop splitting eligible resource accesses into four-element chunks before
op lowering.

[0007]: 0007-the-resret-type.md
[0009]: 0009-DXIL-Function-Scalarization.md
[0010]: 0010-DXIL-Data-Scalarization.md
[0039]: 0039-element-aligned-vectors.md
[DXIL Vectors]: https://github.com/microsoft/hlsl-specs/blob/main/proposals/0030-dxil-vectors.md
[reference compiler]: https://github.com/microsoft/DirectXShaderCompiler/blob/main/utils/hct/hctdb.py
