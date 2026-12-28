# Cleanly: third-party components

Cleanly itself is covered by the
[dt48plus Freeware Licence](https://github.com/dt48plus/NukeCore/blob/main/LICENSE.md). It is built with the
components below, each under its own licence.

## Open Image Denoise 3.0 alpha

Used by Core, the engine for CG renders. Spectral, the engine for camera footage, does not use it.

Copyright Intel Corporation. Licensed under the Apache License, Version 2.0
(http://www.apache.org/licenses/LICENSE-2.0). The text of that licence is inside the download, in
`Cleanly.ofx.bundle/Contents/Resources/OIDN_LICENSE.txt`.

- **Source:** https://github.com/RenderKit/oidn, branch `oidn3`, commit `b5a6e46` of 24 December 2026. There is no
  release of this version yet.
- **What Cleanly takes from it:** the design of its network for a single picture, and the trained weights of that network.
  They are the file `rtvsd_col_alb_nrm_i8.tza` of https://github.com/RenderKit/oidn-weights, commit `8dbb37d`, and they are
  inside `Cleanly.ofx`. The weights are those that Intel published, unchanged.
- **What is changed:** the network is a new implementation, written for Cleanly in C++ and CUDA, for NVIDIA cards and for
  the processor. No library of Intel is in the download. The exposure at which the network sees the picture is set
  by a rule of our own, which also holds on a black background.

This implementation is not made or endorsed by Intel.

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

Spectral, the engine for camera footage, uses a small neural network made for Cleanly. It was trained on frames of
the film *Tears of Steel*, with simulated noise added to them.

*Tears of Steel*: (CC) Blender Foundation | https://mango.blender.org. Licensed under Creative Commons Attribution 3.0
(https://creativecommons.org/licenses/by/3.0/). No frame of the film is in the download.
