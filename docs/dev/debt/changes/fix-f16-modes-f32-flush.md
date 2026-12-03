# shader

## add Functional

- [Scalar f16 add, sub, subrev and mul NaN results through f32](../../../core/shader/recompiler/Translation/src/FloatInstructions.cpp) - the PS5's gfx1013 is not measured. Where these instructions are computed in f32 (a device without native f16, or a module that declares no 16-bit float mode because `SpirvTarget::float32FlushExcludesFloat16Modes` is set), the f16 result is rebuilt from the sources as on the native path: the first NaN of source 0 then source 1, after the negation of `v_sub_f16`'s source 1 or `v_subrev_f16`'s source 0, quieted only with IEEE_MODE=1, or 0xfe00 for an invalid operation. `agc_driver_f16_scalar_arithmetic_nan` pins both paths against the RDNA2 (gfx1036) rows.
