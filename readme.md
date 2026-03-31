# LowsAndUps - A Multi-Tier Separation Kernel
A 64-bit OS designed with hardware-level isolation.

## Architecture
- **HardwareSpace (HWS):** Operates at the lowest level to manage IOMMU, DMA protection, and Virtualization (VT-x).
- **KernelSpace:** High-level kernel functions, drivers, and the scheduler, isolated from direct physical memory access by HWS.

## Goals
- Outperform existing AI-assisted kernels (e.g., Vib-OS) in hardware stability and security.
- Implement true Ring 3 userspace isolation.
