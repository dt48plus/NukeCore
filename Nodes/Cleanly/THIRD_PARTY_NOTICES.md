# Cleanly: third-party components

Cleanly itself is covered by the
[dt48plus Freeware Licence](https://github.com/dt48plus/NukeCore/blob/main/LICENSE.md). It ships with, or is built
with, the components below, each under its own licence. The licence files of Intel Open Image Denoise and of what it
brings are inside the download, in `Cleanly.ofx.bundle/Contents/Resources/oidn/`.

## Intel Open Image Denoise 2.5.1

Used by Core, the engine for CG renders. Spectral does not use it.

Copyright Intel Corporation. Licensed under the Apache License, Version 2.0
(http://www.apache.org/licenses/LICENSE-2.0).
Built from the unmodified v2.5.1 source with the CPU and CUDA devices. The libraries are renamed
`CleanlyOIDN*.dll` so that they never clash with another copy of OIDN loaded in Nuke.
Its trained weights are inside `CleanlyOIDN_core.dll`, unchanged.
Its own third-party notices are in `third-party-programs.txt`: oneTBB, PyTorch, pytorch-msssim, Catch2, CUTLASS and the
oneAPI DPC++ Compiler.

## oneAPI Threading Building Blocks (oneTBB) 2022.3.0

Copyright Intel Corporation. Licensed under the Apache License, Version 2.0. Linked statically into the OIDN
libraries. Notices: `third-party-programs-oneTBB.txt`.

## NVIDIA CUDA Runtime 12.9

Copyright NVIDIA Corporation. Linked statically into `CleanlyOIDN_device_cuda.dll`, under the NVIDIA CUDA Toolkit End
User License Agreement (https://docs.nvidia.com/cuda/eula/index.html).

## OpenFX 1.5.1 Support Library

Copyright OpenFX and contributors to the OpenFX project. SPDX-License-Identifier: BSD-3-Clause.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the
following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the
   following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the
   following disclaimer in the documentation and/or other materials provided with the distribution.
3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote
   products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES,
INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY,
WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## Training footage of Spectral's network

Spectral, the engine for camera footage, ends with a small neural network made for Cleanly. It was trained on frames of
the film *Tears of Steel*, with simulated noise added to them.

*Tears of Steel*: (CC) Blender Foundation | https://mango.blender.org. Licensed under Creative Commons Attribution 3.0
(https://creativecommons.org/licenses/by/3.0/). No frame of the film is in the download.
