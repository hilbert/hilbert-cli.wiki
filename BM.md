# Benchmarking GPU direct access penalty due to containerization with docker

## Involved Linux64 systems:
 * `Arch`: Bleeding edge Arch Linux (GNU/Linux 3.14.40-2-lts x86_64),  CPU: i7 860@2.80GHz with 4 Cores and hyperthreading, RAM: 16 GB with, GPU: NVIDIAGeForce 9300 GS/PCIe/SSE2 supporting OpenGL 3.3.0 / driver: 340.76, (Server&client) Docker: 1.6.1, API: 1.18 / Go: go1.4.2
 * `vm`=`vb`: VB VM with guest Linux: Ubuntu 14.04.2 LTS (GNU/Linux  3.13.0-48-generic x86_64) with  VB GA (4.3.26.r98988),  (Server&client) Docker 1.6.0, API: 1.18 / Go: go1.4.2.   VB (4.3.26.r98988) HOST: MBP OSX 10.6.8, CPU: Intel Core 2 Duo @2.2GHz, RAM: 4GB, GPU: NVIDIA GeForce 8600M GT with 128 MB, VB Guest `vm` settings: all HW accelerations enabled, using CPU: 2 cores at 50%, RAM: 512 MB, Video: 64 MB.

Both hosts have X11, Docker and many packages installed.

## Benchmarking tools:
 * x11perf 1.2
 * glxinfo & glxgears
 * glmark2 (Open GL (ES) 2.0) 2012.08 
 * GpuTest Linux_x64 0.7.0 (http://www.Geeks3D.com/GpuTest/) ( NOTE: no suitable OSX build for comparison :( )
 * OpenArena, Single-threaded

## Setups (in all cases hosts have appropriate LIBGL installed and kernel modules loaded):

 * `baseline`: X11 and benchmarking tools running native on host
 * `docker`: X11 server and Benchmarking tools running in separate Docker containers, sharing X11 unix socket, with direct access to GPU  and LIBGL installed and setup.
 * `Gallium`: one of the above without direct GPU access drivers (via MESA)

## Using `glxgears`:

* CMD: `glxgears -fullscreen -info`

* `vb` baseline and docker:

GL_ | Descr.
:---------- | :--------------:
RENDERER | Chromium
VERSION  | 2.1 Chromium 1.9
VENDOR   | Humper


* `vb` (baseline & docker) & `arch` (docker)  / **`Gallium`**

GL_ | Descr.
:------------ | :--------------:
RENDERER   | Gallium 0.4 on llvmpipe (LLVM 3.4, 128 bits)
VERSION    | 2.1 Mesa 10.1.3
VENDOR     | VMware, Inc.


* `arch` baseline and docker:

GL_ | Descr.
:------------ | :--------------:
RENDERER   | GeForce 9300 GS/PCIe/SSE2
VERSION    | 3.3.0 NVIDIA 340.76
VENDOR     | NVIDIA Corporation

NOTE: glxgears also warns: `Running synchronized to the vertical refresh.  The framerate should be approximately the same as the monitor refresh rate. `

RESULTS: 
 * `baseline` (arch/vm): `~300 frames in 5.0 seconds = ~60 FPS`
 * `arch` / docker: same as baseline 
 * `vm` / docker: at most `295 frames in 5.0 seconds = 58.737 FPS`
 * `Gallium` (`vm` native but *without* direct GPU access (i.e. using software MESA renderer) or `arch` & docker without drivers):
   * `152 frames in 5.0 seconds = 30.367 FPS` or
   * `109 frames in 5.0 seconds = 21.659 FPS`
   

## Using `glmark2 2012.08`:

CMD: 
 * off-screen: `glmark2 --annotate --off-screen`
 * on-screen: `glmark2 --annotate`

NOTE: VB's LIBGL/kernel module has VERLY limited OpenGL support of direct rendering: it is not enough even for glmark2 
(TODO: add links to VB issue reports!):

```
Error: Glmark2 needs OpenGL(ES) version >= 2.0 to run (but version string is: '1.4 (2.1 NVIDIA-1.6.36)')!
```

`glmark2` therefore will fail under VB (in case of direct GPU access via vboxvideo) with the following:

```
OpenGL Warning: glXChooseVisual: ignoring attribute 0x22
OpenGL Warning: glXChooseFBConfig returning NULL, due to attrib=0x2, next=0x1
Error: glXChooseFBConfig() failed
Error: Error: Could not get a valid XVisualInfo!
Error: Error: Couldn't create X Window!
Error: main: Could not initialize canvas
```

 * `arch` native / GPU
   * `off`-screen (glmark2 Score: `675`):

[Test] | options       | FPS | FrameTime
:----- | :------------ | --: | --------:
build | use-vbo=false | 781 | 1.280 ms
build | use-vbo=true | 1177 | 0.850 ms
texture | texture-filter=nearest | 899 | 1.112 ms
texture | texture-filter=linear | 887 | 1.127 ms
texture | texture-filter=mipmap | 961 | 1.041 ms
shading | shading=gouraud | 824 | 1.214 ms
shading | shading=blinn-phong-inf | 817 | 1.224 ms
shading | shading=phong | 608 | 1.645 ms
bump | bump-render=high-poly | 498 | 2.008 ms
bump | bump-render=normals | 1169 | 0.855 ms
bump | bump-render=height | 1093 | 0.915 ms
effect2d | kernel=0,1,0;1,-4,1;0,1,0; | 504 | 1.984 ms
effect2d | kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1; | 229 | 4.367 ms
pulsar | light=false:quads=5:texture=false | 788 | 1.269 ms
desktop | blur-radius=5:effect=blur:passes=1:separable=true:windows=4 | 184 | 5.435 ms
desktop | effect=shadow:windows=4 | 292 | 3.425 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map | 450 | 2.222 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata | 392 | 2.551 ms
buffer | columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map | 469 | 2.132 ms
ideas | speed=duration | 645 | 1.550 ms
jellyfish | <default> | 362 | 2.762 ms
terrain | <default> | 25 | 40.000 ms
conditionals | fragment-steps=0:vertex-steps=0 | 872 | 1.147 ms
conditionals | fragment-steps=5:vertex-steps=0 | 608 | 1.645 ms
conditionals | fragment-steps=0:vertex-steps=5 | 872 | 1.147 ms
function | fragment-complexity=low:fragment-steps=5 | 866 | 1.155 ms
function | fragment-complexity=medium:fragment-steps=5 | 593 | 1.686 ms
loop | fragment-loop=false:fragment-steps=5:vertex-steps=5 | 861 | 1.161 ms
loop | fragment-steps=5:fragment-uniform=false:vertex-steps=5 | 861 | 1.161 ms
loop | fragment-steps=5:fragment-uniform=true:vertex-steps=5 | 689 | 1.451 ms

   * `on`-screen (glmark2 Score: `58`):
   
[Test] | options       | FPS | FrameTime
:----- | :------------ | --: | --------:
build | use-vbo=false | 60 | 16.667 ms
build | use-vbo=true | 60 | 16.667 ms
texture | texture-filter=nearest | 60 | 16.667 ms
texture | texture-filter=linear | 60 | 16.667 ms
texture | texture-filter=mipmap | 60 | 16.667 ms
shading | shading=gouraud | 60 | 16.667 ms
shading | shading=blinn-phong-inf | 60 | 16.667 ms
shading | shading=phong | 60 | 16.667 ms
bump | bump-render=high-poly | 60 | 16.667 ms
bump | bump-render=normals | 60 | 16.667 ms
bump | bump-render=height | 60 | 16.667 ms
effect2d | kernel=0,1,0;1,-4,1;0,1,0; | 60 | 16.667 ms
effect2d | kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1; | 60 | 16.667 ms
pulsar | light=false:quads=5:texture=false | 60 | 16.667 ms
desktop | blur-radius=5:effect=blur:passes=1:separable=true:windows=4 | 60 | 16.667 ms
desktop | effect=shadow:windows=4 | 60 | 16.667 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map | 60 | 16.667 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata | 60 | 16.667 ms
buffer | columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map | 60 | 16.667 ms
ideas | speed=duration | 60 | 16.667 ms
jellyfish | <default> | 60 | 16.667 ms
terrain | <default> | 20 | 50.000 ms
conditionals | fragment-steps=0:vertex-steps=0 | 60 | 16.667 ms
conditionals | fragment-steps=5:vertex-steps=0 | 60 | 16.667 ms
conditionals | fragment-steps=0:vertex-steps=5 | 60 | 16.667 ms
function | fragment-complexity=low:fragment-steps=5 | 60 | 16.667 ms
function | fragment-complexity=medium:fragment-steps=5 | 60 | 16.667 ms
loop | fragment-loop=false:fragment-steps=5:vertex-steps=5 | 60 | 16.667 ms
loop | fragment-steps=5:fragment-uniform=false:vertex-steps=5 | 60 | 16.667 ms
loop | fragment-steps=5:fragment-uniform=true:vertex-steps=5 | 60 | 16.667 ms

 * `arch` / docker / GPU:
   * `off`-screen (glmark2 Score: `676`): 

[Test] | options       | FPS | FrameTime
:----- | :------------ | --: | --------:
build | use-vbo=false | 778 | 1.285 ms
build | use-vbo=true | 1180 | 0.847 ms
texture | texture-filter=nearest | 900 | 1.111 ms
texture | texture-filter=linear | 888 | 1.126 ms
texture | texture-filter=mipmap | 963 | 1.038 ms
shading | shading=gouraud | 825 | 1.212 ms
shading | shading=blinn-phong-inf | 818 | 1.222 ms
shading | shading=phong | 608 | 1.645 ms
bump | bump-render=high-poly | 498 | 2.008 ms
bump | bump-render=normals | 1172 | 0.853 ms
bump | bump-render=height | 1095 | 0.913 ms
effect2d | kernel=0,1,0;1,-4,1;0,1,0; | 508 | 1.969 ms
effect2d | kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1; | 229 | 4.367 ms
pulsar | light=false:quads=5:texture=false | 790 | 1.266 ms
desktop | blur-radius=5:effect=blur:passes=1:separable=true:windows=4 | 183 | 5.464 ms
desktop | effect=shadow:windows=4 | 292 | 3.425 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map | 443 | 2.257 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata | 390 | 2.564 ms
buffer | columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map | 464 | 2.155 ms
ideas | speed=duration | 646 | 1.548 ms
jellyfish | <default> | 363 | 2.755 ms
terrain | <default> | 25 | 40.000 ms
conditionals | fragment-steps=0:vertex-steps=0 | 875 | 1.143 ms
conditionals | fragment-steps=5:vertex-steps=0 | 609 | 1.642 ms
conditionals | fragment-steps=0:vertex-steps=5 | 875 | 1.143 ms
function | fragment-complexity=low:fragment-steps=5 | 869 | 1.151 ms
function | fragment-complexity=medium:fragment-steps=5 | 594 | 1.684 ms
loop | fragment-loop=false:fragment-steps=5:vertex-steps=5 | 864 | 1.157 ms
loop | fragment-steps=5:fragment-uniform=false:vertex-steps=5 | 863 | 1.159 ms
loop | fragment-steps=5:fragment-uniform=true:vertex-steps=5 | 690 | 1.449 ms

   * `on`-screen: (glmark2 Score: `420`):

[Test] | options       | FPS | FrameTime
:----- | :------------ | --: | --------:
build | use-vbo=false | 613 | 1.631 ms
build | use-vbo=true | 586 | 1.706 ms
texture | texture-filter=nearest | 506 | 1.976 ms
texture | texture-filter=linear | 502 | 1.992 ms
texture | texture-filter=mipmap | 526 | 1.901 ms
shading | shading=gouraud | 483 | 2.070 ms
shading | shading=blinn-phong-inf | 479 | 2.088 ms
shading | shading=phong | 399 | 2.506 ms
bump | bump-render=high-poly | 347 | 2.882 ms
bump | bump-render=normals | 583 | 1.715 ms
bump | bump-render=height | 564 | 1.773 ms
effect2d | kernel=0,1,0;1,-4,1;0,1,0; | 356 | 2.809 ms
effect2d | kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1; | 188 | 5.319 ms
pulsar | light=false:quads=5:texture=false | 457 | 2.188 ms
desktop | blur-radius=5:effect=blur:passes=1:separable=true:windows=4 | 163 | 6.135 ms
desktop | effect=shadow:windows=4 | 239 | 4.184 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map | 399 | 2.506 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata | 373 | 2.681 ms
buffer | columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map | 399 | 2.506 ms
ideas | speed=duration | 427 | 2.342 ms
jellyfish | <default> | 276 | 3.623 ms
terrain | <default> | 25 | 40.000 ms
conditionals | fragment-steps=0:vertex-steps=0 | 499 | 2.004 ms
conditionals | fragment-steps=5:vertex-steps=0 | 398 | 2.513 ms
conditionals | fragment-steps=0:vertex-steps=5 | 500 | 2.000 ms
function | fragment-complexity=low:fragment-steps=5 | 497 | 2.012 ms
function | fragment-complexity=medium:fragment-steps=5 | 393 | 2.545 ms
loop | fragment-loop=false:fragment-steps=5:vertex-steps=5 | 496 | 2.016 ms
loop | fragment-steps=5:fragment-uniform=false:vertex-steps=5 | 496 | 2.016 ms
loop | fragment-steps=5:fragment-uniform=true:vertex-steps=5 | 432 | 2.315 ms

 * `arch` / docker / Gallium:
```
** GLX does not support GLX_EXT_swap_control or GLX_MESA_swap_control!
** Failed to set swap interval. Results may be bounded above by refresh rate.
```

   * `off`-screen: (glmark2 Score: `297`):

[Test] | options       | FPS | FrameTime
:----- | :------------ | --: | --------:
build | use-vbo=false | 264 | 3.788 ms
build | use-vbo=true | 272 | 3.676 ms
texture | texture-filter=nearest | 951 | 1.052 ms
texture | texture-filter=linear | 756 | 1.323 ms
texture | texture-filter=mipmap | 592 | 1.689 ms
shading | shading=gouraud | 184 | 5.435 ms
shading | shading=blinn-phong-inf | 167 | 5.988 ms
shading | shading=phong | 155 | 6.452 ms
bump | bump-render=high-poly | 96 | 10.417 ms
bump | bump-render=normals | 691 | 1.447 ms
bump | bump-render=height | 623 | 1.605 ms
effect2d | kernel=0,1,0;1,-4,1;0,1,0; | 385 | 2.597 ms
effect2d | kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1; | 196 | 5.102 ms
pulsar | light=false:quads=5:texture=false | 535 | 1.869 ms
desktop | blur-radius=5:effect=blur:passes=1:separable=true:windows=4 | 50 | 20.000 ms
desktop | effect=shadow:windows=4 | 187 | 5.348 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map | 121 | 8.264 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata | 119 | 8.403 ms
buffer | columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map | 121 | 8.264 ms
ideas | speed=duration | 181 | 5.525 ms
jellyfish | <default> | 100 | 10.000 ms
terrain | <default> | 6 | 166.667 ms
conditionals | fragment-steps=0:vertex-steps=0 | 293 | 3.413 ms
conditionals | fragment-steps=5:vertex-steps=0 | 248 | 4.032 ms
conditionals | fragment-steps=0:vertex-steps=5 | 278 | 3.597 ms
function | fragment-complexity=low:fragment-steps=5 | 286 | 3.497 ms
function | fragment-complexity=medium:fragment-steps=5 | 267 | 3.745 ms
loop | fragment-loop=false:fragment-steps=5:vertex-steps=5 | 273 | 3.663 ms
loop | fragment-steps=5:fragment-uniform=false:vertex-steps=5 | 279 | 3.584 ms
loop | fragment-steps=5:fragment-uniform=true:vertex-steps=5 | 252 | 3.968 ms

   * `on`-screen: (glmark2 Score: `41`):

[Test] | options       | FPS | FrameTime
:----- | :------------ | --: | --------:
build | use-vbo=false | 47 | 21.277 ms
build | use-vbo=true | 46 | 21.739 ms
texture | texture-filter=nearest | 53 | 18.868 ms
texture | texture-filter=linear | 52 | 19.231 ms
texture | texture-filter=mipmap | 51 | 19.608 ms
shading | shading=gouraud | 40 | 25.000 ms
shading | shading=blinn-phong-inf | 40 | 25.000 ms
shading | shading=phong | 38 | 26.316 ms
bump | bump-render=high-poly | 31 | 32.258 ms
bump | bump-render=normals | 53 | 18.868 ms
bump | bump-render=height | 52 | 19.231 ms
effect2d | kernel=0,1,0;1,-4,1;0,1,0; | 48 | 20.833 ms
effect2d | kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1; | 43 | 23.256 ms
pulsar | light=false:quads=5:texture=false | 50 | 20.000 ms
desktop | blur-radius=5:effect=blur:passes=1:separable=true:windows=4 | 26 | 38.462 ms
desktop | effect=shadow:windows=4 | 40 | 25.000 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map | 33 | 30.303 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata | 33 | 30.303 ms
buffer | columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map | 33 | 30.303 ms
ideas | speed=duration | 40 | 25.000 ms
jellyfish | <default> | 33 | 30.303 ms
terrain | <default> | 6 | 166.667 ms
conditionals | fragment-steps=0:vertex-steps=0 | 46 | 21.739 ms
conditionals | fragment-steps=5:vertex-steps=0 | 44 | 22.727 ms
conditionals | fragment-steps=0:vertex-steps=5 | 45 | 22.222 ms
function | fragment-complexity=low:fragment-steps=5 | 45 | 22.222 ms
function | fragment-complexity=medium:fragment-steps=5 | 44 | 22.727 ms
loop | fragment-loop=false:fragment-steps=5:vertex-steps=5 | 45 | 22.222 ms
loop | fragment-steps=5:fragment-uniform=false:vertex-steps=5 | 45 | 22.222 ms
loop | fragment-steps=5:fragment-uniform=true:vertex-steps=5 | 44 | 22.727 ms

 * `vb` / Gallium (glmark2 Score: `26`) 
   * on/off -screen???

[Test] | options       | FPS | FrameTime
:----- | :------------ | --: | --------:
build | use-vbo=false | 48 | 20.833 ms
build | use-vbo=true | 49 | 20.408 ms
texture | texture-filter=nearest | 54 | 18.519 ms
texture | texture-filter=linear | 49 | 20.408 ms
texture | texture-filter=mipmap | 44 | 22.727 ms
shading | shading=gouraud | 35 | 28.571 ms
shading | shading=blinn-phong-inf | 29 | 34.483 ms
shading | shading=phong | 25 | 40.000 ms
bump | bump-render=high-poly | 16 | 62.500 ms
bump | bump-render=normals | 52 | 19.231 ms
bump | bump-render=height | 46 | 21.739 ms
effect2d | kernel=0,1,0;1,-4,1;0,1,0; | 20 | 50.000 ms
effect2d | kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1; | 10 | 100.000 ms
pulsar | light=false:quads=5:texture=false | 36 | 27.778 ms
desktop | blur-radius=5:effect=blur:passes=1:separable=true:windows=4 | 4 | 250.000 ms
desktop | effect=shadow:windows=4 | 10 | 100.000 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map | 17 | 58.824 ms
buffer | columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata | 17 | 58.824 ms
buffer | columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map | 17 | 58.824 ms
ideas | speed=duration | 20 | 50.000 ms
jellyfish | <default> | 8 | 125.000 ms
terrain | <default> | 0 | inf ms
conditionals | fragment-steps=0:vertex-steps=0 | 31 | 32.258 ms
conditionals | fragment-steps=5:vertex-steps=0 | 17 | 58.824 ms
conditionals | fragment-steps=0:vertex-steps=5 | 31 | 32.258 ms
function | fragment-complexity=low:fragment-steps=5 | 24 | 41.667 ms
function | fragment-complexity=medium:fragment-steps=5 | 17 | 58.824 ms
loop | fragment-loop=false:fragment-steps=5:vertex-steps=5 | 24 | 41.667 ms
loop | fragment-steps=5:fragment-uniform=false:vertex-steps=5 | 25 | 40.000 ms
loop | fragment-steps=5:fragment-uniform=true:vertex-steps=5 | 21 | 47.619 ms


### Using Gpu-Test 0.7.0 (URL?):

NOTE: `GpuTest` needs even more OpenGL support and will also fail on VB similarly to `glmark2` 
after reporting a bunch of `function is no-op`'s.

CMD: `...PATH.../GpuTest-all.sh`:

unless otherwise stated GPU details are as follows:

* on `arch`:

Renderer | ApiVersion | Width | Height | Fullscreen | AntiAliasing
-------- | ---------- | ----- | ------ | ---------- | ------------ 
GeForce 9300 GS/PCIe/SSE2 | 3.3.0 NVIDIA 340.76 | 800 | 600 | NO | Off


* inside Ubuntu without direct rendering:

Renderer | ApiVersion | Width | Height | Fullscreen | AntiAliasing
-------- | ---------- | ----- | ------ | ---------- | ------------ 
Gallium 0.4 on llvmpipe (LLVM 3.4, 128 bits) | 2.1 Mesa 10.1.3 | 800 | 600 | NO | Off


 * `arch` baseline:

Module | AvgFPS | Duration | MaxGpuTemp | Score
------ | ------ | -------- | ---------- | -----:
Triangle | 576 | 60000 | 0 | 34593
Plot3D | 23 | 60000 | 0 | 1409
FurMark | 2 | 60000 | 0 | 155
GiMark | 1 | 60000 | 0 | 101
PixMark Piano | 0 | 60000 | 0 | 31
PixMark Volplosion | 1 | 60000 | 0 | 84


 * `arch` docker 

Module | AvgFPS | Duration | MaxGpuTemp | Score
------ | ------ | -------- | ---------- | -----:
Triangle | 577 | 60000 | 0 | 34651
Plot3D | 23 | 60000 | 0 | 1409
FurMark | 2 | 60000 | 0 | 155
GiMark | 1 | 60000 | 0 | 101
PixMark Piano | 0 | 60000 | 0 | 31
PixMark Volplosion | 1 | 60000 | 0 | 84


 * `arch` / docker / Gallium (note setting `LIBGL_` had no effect):

Module   | AvgFPS | Duration | MaxGpuTemp | Score
------   | :----: | -------- | ---------- | -----:
Triangle | 54     | 60000    | 0          | 3262
Plot3D   | 4      | 60000    | 0          | 243
FurMark  | 0      | 60000    | 0          | 32
PixMark Volplosion | 0 | 60000 | 0        | 57

 * `vb` / Gallium: 

** REDO IN WIN 800x600 **

Renderer | ApiVersion | Width | Height | Fullscreen | AntiAliasing 
-------- | ---------- | ----- | ------ | ---------- | ------------ 
Gallium 0.4 on llvmpipe (LLVM 3.4, 128 bits) | 2.1 Mesa 10.1.3 | **1280** | **1024** | **YES** | Off


Module   | AvgFPS | Duration [ms] | Score [points]
------   | :-----: | -------- | ---------- | -----:
Triangle | 18 | 60000 | 1104
Plot3D | 0 | 60000 | 59
FurMark | 0 | 60000 | 2
PixMark Volplosion | 0 | 60000 | 2



### x11perf

CMD: 
 * `short`: `x11perf -sync -repeat 1 -dot -line100 -rect100 -circle100 -scroll100 -shmput100 -ftext`
 * `full`: `x11perf -sync -repeat 1 -all` (TODO: too long! :( )

RESULTS:

 * `arch` baseline / GPU

score/sec | desc
--------: | :----- 
25700000 | Dot
  108000 | 100x100 rectangle
 3170000 |  100-pixel line
  166000 |  100-pixel circle
 4490000 |  Char in 80-char line (6x13)
   46200 |  Scroll 100x100 pixels
   25200 |  ShmPutImage 100x100 square

 * `arch` / docker / GPU

score/sec | desc
--------: | :----- 
23900000 |  Dot
108000 |  100x100 rectangle
3180000 |  100-pixel line
164000 |  100-pixel circle
2790000 |  Char in 80-char line (6x13)
 45400 |  Scroll 100x100 pixels
 25600 |  ShmPutImage 100x100 square

 * `arch` / docker / Gallium:

score/sec | desc
--------: | :----- 
5370000|  Dot
  4370 |  100x100 rectangle
 93700 |  100-pixel line
 23100 |  100-pixel circle
341000 |  Char in 80-char line (6x13)
  2520 |  Scroll 100x100 pixels
  2490 |  ShmPutImage 100x100 square

 * `vb` / baseline :

score/sec | desc
--------: | :----- 
1530000|  Dot
 28000 |  100x100 rectangle
344000 |  100-pixel line
 91900 |  100-pixel circle
 78800 |  Char in 80-char line (6x13)
   912 |  Scroll 100x100 pixels
   930 |  ShmPutImage 100x100 square


 * `vb` / docker :

score/sec | desc
--------: | :----- 
1520000|  Dot
 25800 |  100x100 rectangle
229000 |  100-pixel line
 89000 |  100-pixel circle
 82500 |  Char in 80-char line (6x13)
  1010 |  Scroll 100x100 pixels
   882 |  ShmPutImage 100x100 square

 
 * `vb` / baseline / `Gallium` :

score/sec | desc
--------: | :----- 
1320000|  Dot
 21800 |  100x100 rectangle
325000 |  100-pixel line
102000 |  100-pixel circle
 94300 |  Char in 80-char line (6x13)
  1010 |  Scroll 100x100 pixels
  1010 |  ShmPutImage 100x100 square
 
 
### Openarena: 

* `vb` native & docker: ~20 fps
* `vb` without direct GPU access: ~1 fps

TODO: `arch`
