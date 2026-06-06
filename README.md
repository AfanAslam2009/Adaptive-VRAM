# Adaptive-VRAM
Adaptive-VRAM is a software-defined framework that eliminates GPU VRAM bottlenecks on legacy hardware. It tracks frame-time latency and, when VRAM limits are reached, dynamically scales texture resolutions via mip-mapping. Simultaneously, it reclaims system RAM to create a high-speed buffer, bypassing slow storage-based page files &amp;preventing crash
