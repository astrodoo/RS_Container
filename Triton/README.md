# TRITON Apptainer image for Argon

`triton.def` builds TRITON 2.1.1 (Kokkos CUDA backend, OpenMPI, GDAL/GeoTIFF)
on `nvidia/cuda` Ubuntu 22.04. Multi-stage: the final image only has the
CUDA runtime, OpenMPI, GDAL and `triton.exe` plus the example inputs.

## 1. Build (not on Argon)

Argon cannot build containers; build on a Linux machine where you have root
or `--fakeroot` (Apptainer >= 1.1 for `%arguments`/`--build-arg`):

    apptainer build --build-arg KOKKOS_ARCH=AMPERE80 triton-a100.sif triton.def

Kokkos compiles for one GPU architecture, so build one image per GPU type you
want to use. Argon GPU -> `KOKKOS_ARCH`:

| Argon resource | GPU | KOKKOS_ARCH |
|---|---|---|
| p100 | P100 | PASCAL60 |
| 1080ti, p40 | GTX 1080 Ti, P40 | PASCAL61 |
| v100, titanv | V100, Titan V | VOLTA70 |
| 2080ti, rtx8000 | RTX 2080 Ti, RTX 8000 | TURING75 |
| a100 | A100 | AMPERE80 |
| a40 | A40 | AMPERE86 |
| l40s, l4, rtx6000ada | L40S, L4, RTX 6000 Ada | ADA89 |
| h100 | H100 | HOPPER90 |

K80 (Kepler) is not supported by CUDA 12. To change versions:
`--build-arg CUDA_VERSION=12.2.2` or `--build-arg TRITON_REF=<tag>`.
The CUDA toolkit in the image must be supported by Argon's NVIDIA driver
(check `nvidia-smi` on a GPU node); `--nv` supplies the host driver libraries.

Copy the `.sif` to Argon (e.g. `scp` to `~/containers/`).

## 2. Run on Argon

Always run on a GPU node through SGE (not on the login node):

    qsub triton_gpu.job                     # edit GPU request + SIF path first
    qlogin -l a100=true                     # or interactively

    apptainer run --nv triton-a100.sif input/paraboloid/paraboloid.cfg
    apptainer exec --nv triton-a100.sif nvidia-smi

TRITON config files use paths relative to the working directory, so run from a
directory containing your `input/` (examples live in `/opt/triton/input`).
Home and scratch are visible in the container automatically; use
`/nfsscratch/$USER/...` for output. If dot files in `$HOME` cause trouble, add
`-H /nfsscratch/$USER/apptainer_home`.

For several GPUs on one node, request `-l ngpus=N`, set `TRITON_NP=N`
(one MPI rank per GPU).

## Notes / caveats

- Not built or tested by the author of this file: no Docker/Apptainer/GPU was
  available while writing it. Expect to iterate once on the first build.
- Multi-node MPI is not set up (the container uses its own OpenMPI). Single
  node, multi-GPU is the intended scope.
- Multi-GPU rank-to-device mapping relies on Kokkos defaults; verify with
  `nvidia-smi` that each rank uses its own GPU.
