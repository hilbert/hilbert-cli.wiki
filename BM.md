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
```
GL_RENDERER   = Chromium
GL_VERSION    = 2.1 Chromium 1.9
GL_VENDOR     = Humper
```

* `vb` (baseline & docker) & `arch` (docker)  / **`Gallium`**

```
GL_RENDERER   = Gallium 0.4 on llvmpipe (LLVM 3.4, 128 bits)
GL_VERSION    = 2.1 Mesa 10.1.3
GL_VENDOR     = VMware, Inc.
```


* `arch` baseline and docker:
```
GL_RENDERER   = GeForce 9300 GS/PCIe/SSE2
GL_VERSION    = 3.3.0 NVIDIA 340.76
GL_VENDOR     = NVIDIA Corporation
```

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
```
[build] use-vbo=false: FPS: 781 FrameTime: 1.280 ms
[build] use-vbo=true: FPS: 1177 FrameTime: 0.850 ms
[texture] texture-filter=nearest: FPS: 899 FrameTime: 1.112 ms
[texture] texture-filter=linear: FPS: 887 FrameTime: 1.127 ms
[texture] texture-filter=mipmap: FPS: 961 FrameTime: 1.041 ms
[shading] shading=gouraud: FPS: 824 FrameTime: 1.214 ms
[shading] shading=blinn-phong-inf: FPS: 817 FrameTime: 1.224 ms
[shading] shading=phong: FPS: 608 FrameTime: 1.645 ms
[bump] bump-render=high-poly: FPS: 498 FrameTime: 2.008 ms
[bump] bump-render=normals: FPS: 1169 FrameTime: 0.855 ms
[bump] bump-render=height: FPS: 1093 FrameTime: 0.915 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 504 FrameTime: 1.984 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 229 FrameTime: 4.367 ms
[pulsar] light=false:quads=5:texture=false: FPS: 788 FrameTime: 1.269 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 184 FrameTime: 5.435 ms
[desktop] effect=shadow:windows=4: FPS: 292 FrameTime: 3.425 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 450 FrameTime: 2.222 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 392 FrameTime: 2.551 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 469 FrameTime: 2.132 ms
[ideas] speed=duration: FPS: 645 FrameTime: 1.550 ms
[jellyfish] <default>: FPS: 362 FrameTime: 2.762 ms
[terrain] <default>: FPS: 25 FrameTime: 40.000 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 872 FrameTime: 1.147 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 608 FrameTime: 1.645 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 872 FrameTime: 1.147 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 866 FrameTime: 1.155 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 593 FrameTime: 1.686 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 861 FrameTime: 1.161 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 861 FrameTime: 1.161 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 689 FrameTime: 1.451 ms
```
   * `on`-screen (glmark2 Score: `58`):
```
[build] use-vbo=false: FPS: 60 FrameTime: 16.667 ms
[build] use-vbo=true: FPS: 60 FrameTime: 16.667 ms
[texture] texture-filter=nearest: FPS: 60 FrameTime: 16.667 ms
[texture] texture-filter=linear: FPS: 60 FrameTime: 16.667 ms
[texture] texture-filter=mipmap: FPS: 60 FrameTime: 16.667 ms
[shading] shading=gouraud: FPS: 60 FrameTime: 16.667 ms
[shading] shading=blinn-phong-inf: FPS: 60 FrameTime: 16.667 ms
[shading] shading=phong: FPS: 60 FrameTime: 16.667 ms
[bump] bump-render=high-poly: FPS: 60 FrameTime: 16.667 ms
[bump] bump-render=normals: FPS: 60 FrameTime: 16.667 ms
[bump] bump-render=height: FPS: 60 FrameTime: 16.667 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 60 FrameTime: 16.667 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 60 FrameTime: 16.667 ms
[pulsar] light=false:quads=5:texture=false: FPS: 60 FrameTime: 16.667 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 60 FrameTime: 16.667 ms
[desktop] effect=shadow:windows=4: FPS: 60 FrameTime: 16.667 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 60 FrameTime: 16.667 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 60 FrameTime: 16.667 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 60 FrameTime: 16.667 ms
[ideas] speed=duration: FPS: 60 FrameTime: 16.667 ms
[jellyfish] <default>: FPS: 60 FrameTime: 16.667 ms
[terrain] <default>: FPS: 20 FrameTime: 50.000 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 60 FrameTime: 16.667 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 60 FrameTime: 16.667 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 60 FrameTime: 16.667 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 60 FrameTime: 16.667 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 60 FrameTime: 16.667 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 60 FrameTime: 16.667 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 60 FrameTime: 16.667 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 60 FrameTime: 16.667 ms
```

 * `arch` / docker / GPU:
   * `off`-screen (glmark2 Score: `676`): 
```
[build] use-vbo=false: FPS: 778 FrameTime: 1.285 ms
[build] use-vbo=true: FPS: 1180 FrameTime: 0.847 ms
[texture] texture-filter=nearest: FPS: 900 FrameTime: 1.111 ms
[texture] texture-filter=linear: FPS: 888 FrameTime: 1.126 ms
[texture] texture-filter=mipmap: FPS: 963 FrameTime: 1.038 ms
[shading] shading=gouraud: FPS: 825 FrameTime: 1.212 ms
[shading] shading=blinn-phong-inf: FPS: 818 FrameTime: 1.222 ms
[shading] shading=phong: FPS: 608 FrameTime: 1.645 ms
[bump] bump-render=high-poly: FPS: 498 FrameTime: 2.008 ms
[bump] bump-render=normals: FPS: 1172 FrameTime: 0.853 ms
[bump] bump-render=height: FPS: 1095 FrameTime: 0.913 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 508 FrameTime: 1.969 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 229 FrameTime: 4.367 ms
[pulsar] light=false:quads=5:texture=false: FPS: 790 FrameTime: 1.266 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 183 FrameTime: 5.464 ms
[desktop] effect=shadow:windows=4: FPS: 292 FrameTime: 3.425 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 443 FrameTime: 2.257 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 390 FrameTime: 2.564 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 464 FrameTime: 2.155 ms
[ideas] speed=duration: FPS: 646 FrameTime: 1.548 ms
[jellyfish] <default>: FPS: 363 FrameTime: 2.755 ms
[terrain] <default>: FPS: 25 FrameTime: 40.000 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 875 FrameTime: 1.143 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 609 FrameTime: 1.642 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 875 FrameTime: 1.143 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 869 FrameTime: 1.151 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 594 FrameTime: 1.684 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 864 FrameTime: 1.157 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 863 FrameTime: 1.159 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 690 FrameTime: 1.449 ms
```
   * `on`-screen: (glmark2 Score: `420`):
```
[build] use-vbo=false: FPS: 613 FrameTime: 1.631 ms
[build] use-vbo=true: FPS: 586 FrameTime: 1.706 ms
[texture] texture-filter=nearest: FPS: 506 FrameTime: 1.976 ms
[texture] texture-filter=linear: FPS: 502 FrameTime: 1.992 ms
[texture] texture-filter=mipmap: FPS: 526 FrameTime: 1.901 ms
[shading] shading=gouraud: FPS: 483 FrameTime: 2.070 ms
[shading] shading=blinn-phong-inf: FPS: 479 FrameTime: 2.088 ms
[shading] shading=phong: FPS: 399 FrameTime: 2.506 ms
[bump] bump-render=high-poly: FPS: 347 FrameTime: 2.882 ms
[bump] bump-render=normals: FPS: 583 FrameTime: 1.715 ms
[bump] bump-render=height: FPS: 564 FrameTime: 1.773 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 356 FrameTime: 2.809 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 188 FrameTime: 5.319 ms
[pulsar] light=false:quads=5:texture=false: FPS: 457 FrameTime: 2.188 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 163 FrameTime: 6.135 ms
[desktop] effect=shadow:windows=4: FPS: 239 FrameTime: 4.184 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 399 FrameTime: 2.506 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 373 FrameTime: 2.681 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 399 FrameTime: 2.506 ms
[ideas] speed=duration: FPS: 427 FrameTime: 2.342 ms
[jellyfish] <default>: FPS: 276 FrameTime: 3.623 ms
[terrain] <default>: FPS: 25 FrameTime: 40.000 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 499 FrameTime: 2.004 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 398 FrameTime: 2.513 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 500 FrameTime: 2.000 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 497 FrameTime: 2.012 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 393 FrameTime: 2.545 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 496 FrameTime: 2.016 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 496 FrameTime: 2.016 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 432 FrameTime: 2.315 ms
```

 * `arch` / docker / Gallium:
```
** GLX does not support GLX_EXT_swap_control or GLX_MESA_swap_control!
** Failed to set swap interval. Results may be bounded above by refresh rate.
```

   * `off`-screen: (glmark2 Score: `297`):
```
[build] use-vbo=false: FPS: 264 FrameTime: 3.788 ms
[build] use-vbo=true: FPS: 272 FrameTime: 3.676 ms
[texture] texture-filter=nearest: FPS: 951 FrameTime: 1.052 ms
[texture] texture-filter=linear: FPS: 756 FrameTime: 1.323 ms
[texture] texture-filter=mipmap: FPS: 592 FrameTime: 1.689 ms
[shading] shading=gouraud: FPS: 184 FrameTime: 5.435 ms
[shading] shading=blinn-phong-inf: FPS: 167 FrameTime: 5.988 ms
[shading] shading=phong: FPS: 155 FrameTime: 6.452 ms
[bump] bump-render=high-poly: FPS: 96 FrameTime: 10.417 ms
[bump] bump-render=normals: FPS: 691 FrameTime: 1.447 ms
[bump] bump-render=height: FPS: 623 FrameTime: 1.605 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 385 FrameTime: 2.597 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 196 FrameTime: 5.102 ms
[pulsar] light=false:quads=5:texture=false: FPS: 535 FrameTime: 1.869 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 50 FrameTime: 20.000 ms
[desktop] effect=shadow:windows=4: FPS: 187 FrameTime: 5.348 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 121 FrameTime: 8.264 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 119 FrameTime: 8.403 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 121 FrameTime: 8.264 ms
[ideas] speed=duration: FPS: 181 FrameTime: 5.525 ms
[jellyfish] <default>: FPS: 100 FrameTime: 10.000 ms
[terrain] <default>: FPS: 6 FrameTime: 166.667 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 293 FrameTime: 3.413 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 248 FrameTime: 4.032 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 278 FrameTime: 3.597 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 286 FrameTime: 3.497 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 267 FrameTime: 3.745 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 273 FrameTime: 3.663 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 279 FrameTime: 3.584 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 252 FrameTime: 3.968 ms
```
   * `on`-screen: (glmark2 Score: `41`):
```
[build] use-vbo=false: FPS: 47 FrameTime: 21.277 ms
[build] use-vbo=true: FPS: 46 FrameTime: 21.739 ms
[texture] texture-filter=nearest: FPS: 53 FrameTime: 18.868 ms
[texture] texture-filter=linear: FPS: 52 FrameTime: 19.231 ms
[texture] texture-filter=mipmap: FPS: 51 FrameTime: 19.608 ms
[shading] shading=gouraud: FPS: 40 FrameTime: 25.000 ms
[shading] shading=blinn-phong-inf: FPS: 40 FrameTime: 25.000 ms
[shading] shading=phong: FPS: 38 FrameTime: 26.316 ms
[bump] bump-render=high-poly: FPS: 31 FrameTime: 32.258 ms
[bump] bump-render=normals: FPS: 53 FrameTime: 18.868 ms
[bump] bump-render=height: FPS: 52 FrameTime: 19.231 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 48 FrameTime: 20.833 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 43 FrameTime: 23.256 ms
[pulsar] light=false:quads=5:texture=false: FPS: 50 FrameTime: 20.000 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 26 FrameTime: 38.462 ms
[desktop] effect=shadow:windows=4: FPS: 40 FrameTime: 25.000 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 33 FrameTime: 30.303 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 33 FrameTime: 30.303 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 33 FrameTime: 30.303 ms
[ideas] speed=duration: FPS: 40 FrameTime: 25.000 ms
[jellyfish] <default>: FPS: 33 FrameTime: 30.303 ms
[terrain] <default>: FPS: 6 FrameTime: 166.667 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 46 FrameTime: 21.739 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 44 FrameTime: 22.727 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 45 FrameTime: 22.222 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 45 FrameTime: 22.222 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 44 FrameTime: 22.727 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 45 FrameTime: 22.222 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 45 FrameTime: 22.222 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 44 FrameTime: 22.727 ms
```

 * `vb` / Gallium (glmark2 Score: `26`) 
   * on/off -screen???
```
[build] use-vbo=false: FPS: 48 FrameTime: 20.833 ms
[build] use-vbo=true: FPS: 49 FrameTime: 20.408 ms
[texture] texture-filter=nearest: FPS: 54 FrameTime: 18.519 ms
[texture] texture-filter=linear: FPS: 49 FrameTime: 20.408 ms
[texture] texture-filter=mipmap: FPS: 44 FrameTime: 22.727 ms
[shading] shading=gouraud: FPS: 35 FrameTime: 28.571 ms
[shading] shading=blinn-phong-inf: FPS: 29 FrameTime: 34.483 ms
[shading] shading=phong: FPS: 25 FrameTime: 40.000 ms
[bump] bump-render=high-poly: FPS: 16 FrameTime: 62.500 ms
[bump] bump-render=normals: FPS: 52 FrameTime: 19.231 ms
[bump] bump-render=height: FPS: 46 FrameTime: 21.739 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 20 FrameTime: 50.000 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 10 FrameTime: 100.000 ms
[pulsar] light=false:quads=5:texture=false: FPS: 36 FrameTime: 27.778 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 4 FrameTime: 250.000 ms
[desktop] effect=shadow:windows=4: FPS: 10 FrameTime: 100.000 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 17 FrameTime: 58.824 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 17 FrameTime: 58.824 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 17 FrameTime: 58.824 ms
[ideas] speed=duration: FPS: 20 FrameTime: 50.000 ms
[jellyfish] <default>: FPS: 8 FrameTime: 125.000 ms
[terrain] <default>: FPS: 0 FrameTime: inf ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 31 FrameTime: 32.258 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 17 FrameTime: 58.824 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 31 FrameTime: 32.258 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 24 FrameTime: 41.667 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 17 FrameTime: 58.824 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 24 FrameTime: 41.667 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 25 FrameTime: 40.000 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 21 FrameTime: 47.619 ms
```



### Using Gpu-Test 0.7.0 (URL?):

NOTE: `GpuTest` needs even more OpenGL support and will also fail on VB similarly to `glmark2` 
after reporting a bunch of `function is no-op`'s.

CMD: `...PATH.../GpuTest-all.sh`:

 * `arch` baseline:
```
Renderer: GeForce 9300 GS/PCIe/SSE2
ApiVersion: 3.3.0 NVIDIA 340.76
Width: 800
Height: 600
Fullscreen: NO
AntiAliasing: Off
```

```
Module,AvgFPS,Duration,MaxGpuTemp,Score

Triangle,576,60000,0,34593
Plot3D,23,60000,0,1409
FurMark,2,60000,0,155
GiMark,1,60000,0,101
PixMark Piano,0,60000,0,31
PixMark Volplosion,1,60000,0,84
```


 * `arch` docker 
```
Renderer: GeForce 9300 GS/PCIe/SSE2
ApiVersion: 3.3.0 NVIDIA 340.76
Width: 800
Height: 600
Fullscreen: NO
AntiAliasing: Off
```

```
Module,AvgFPS,Duration,MaxGpuTemp,Score

Triangle,577,60000,0,34651
Plot3D,23,60000,0,1409
FurMark,2,60000,0,155
GiMark,1,60000,0,101
PixMark Piano,0,60000,0,31
PixMark Volplosion,1,60000,0,84
```

 * `arch` / docker / Gallium (note setting `LIBGL_` had no effect):

```
Renderer: Gallium 0.4 on llvmpipe (LLVM 3.4, 128 bits)
ApiVersion: 2.1 Mesa 10.1.3
Width: 800
Height: 600
Fullscreen: NO
AntiAliasing: Off
```
 
```
Module,AvgFPS,Duration,MaxGpuTemp,Score

Triangle,54,60000,0,3262
Plot3D,4,60000,0,243
FurMark,0,60000,0,32
PixMark Volplosion,0,60000,0,57
``` 

 * `vb` / Gallium: 
``` 
REDO 800x600
``` 

```
Module: Triangle
Score: 1104 points (FPS: 18)
Settings:
- 1280x1024 fullscreen
- antialiasing: Off
- duration: 60000 ms
Renderer:
- Gallium 0.4 on llvmpipe (LLVM 3.4, 128 bits)
- OpenGL: 2.1 Mesa 10.1.3

Module: Plot3D
Score: 59 points (FPS: 0)
Settings:
- 1280x1024 fullscreen
- antialiasing: Off
- duration: 60000 ms
Renderer:
- Gallium 0.4 on llvmpipe (LLVM 3.4, 128 bits)
- OpenGL: 2.1 Mesa 10.1.3

Module: FurMark
Score: 2 points (FPS: 0)
Settings:
- 1280x1024 fullscreen
- antialiasing: Off
- duration: 60000 ms
Renderer:
- Gallium 0.4 on llvmpipe (LLVM 3.4, 128 bits)
- OpenGL: 2.1 Mesa 10.1.3

Module: PixMark Volplosion
Score: 2 points (FPS: 0)
Settings:
- 1280x1024 fullscreen
- antialiasing: Off
- duration: 60000 ms
Renderer:
- Gallium 0.4 on llvmpipe (LLVM 3.4, 128 bits)
- OpenGL: 2.1 Mesa 10.1.3
```



### x11perf

CMD: 
 * `short`: `x11perf -sync -repeat 1 -dot -line100 -rect100 -circle100 -scroll100 -shmput100 -ftext`
 * `full`: `x11perf -sync -repeat 1 -all` (TODO: too long! :( )

RESULTS:

 * `arch` baseline / GPU
```
25700000.0/sec: Dot
108000.0/sec: 100x100 rectangle
3170000.0/sec: 100-pixel line
166000.0/sec: 100-pixel circle
4490000.0/sec: Char in 80-char line (6x13)
46200.0/sec: Scroll 100x100 pixels
25200.0/sec: ShmPutImage 100x100 square
```
 * `arch` / docker / GPU
```
23900000.0/sec: Dot
108000.0/sec: 100x100 rectangle
3180000.0/sec: 100-pixel line
164000.0/sec: 100-pixel circle
2790000.0/sec: Char in 80-char line (6x13)
 45400.0/sec: Scroll 100x100 pixels
 25600.0/sec: ShmPutImage 100x100 square
```
 * `arch` / docker / Gallium:
```
5370000.0/sec: Dot
  4370.0/sec: 100x100 rectangle
 93700.0/sec: 100-pixel line
 23100.0/sec: 100-pixel circle
341000.0/sec: Char in 80-char line (6x13)
  2520.0/sec: Scroll 100x100 pixels
  2490.0/sec: ShmPutImage 100x100 square
```
 * `vb` / baseline :
```
1530000.0/sec: Dot
 28000.0/sec: 100x100 rectangle
344000.0/sec: 100-pixel line
 91900.0/sec: 100-pixel circle
 78800.0/sec: Char in 80-char line (6x13)
   912.0/sec: Scroll 100x100 pixels
   930.0/sec: ShmPutImage 100x100 square
```

 * `vb` / docker :
```
1520000.0/sec: Dot
 25800.0/sec: 100x100 rectangle
229000.0/sec: 100-pixel line
 89000.0/sec: 100-pixel circle
 82500.0/sec: Char in 80-char line (6x13)
  1010.0/sec: Scroll 100x100 pixels
   882.0/sec: ShmPutImage 100x100 square
```

 
 * `vb` / baseline / `Gallium` :
```
1320000.0/sec: Dot
 21800.0/sec: 100x100 rectangle
325000.0/sec: 100-pixel line
102000.0/sec: 100-pixel circle
 94300.0/sec: Char in 80-char line (6x13)
  1010.0/sec: Scroll 100x100 pixels
  1010.0/sec: ShmPutImage 100x100 square
``` 
 
 
### Openarena: 

* `vb` native & docker: ~20 fps
* `vb` without direct GPU access: ~1 fps

TODO: `arch`
