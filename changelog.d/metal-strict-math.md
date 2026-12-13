+++
category = "added"
area = "metal"
+++

Added `PipelineCompilationOptions::metal_strict_math` to request safe arithmetic and precise math functions for Naga-generated Metal shaders. Set the new field to `false` or use `..Default::default()` to keep the previous behavior.
