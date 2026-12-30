+++
category = "added"
area = "general"
pr = 10247
author = "castano"
+++

Added `Features::TEXTURE_COMPRESSION_UNALIGNED` (WebGPU's `texture-compression-unaligned`), which allows creating block-compressed textures whose size is not a multiple of the texel block dimensions. Supported on all backends, where the driver supports it.
