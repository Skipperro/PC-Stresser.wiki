## Download

* [Windows 64-bit](https://github.com/Skipperro/PC-Stresser/releases/download/0.1/PC-Stresser-Win64.zip)
* [Linux 64-bit](https://github.com/Skipperro/PC-Stresser/releases/download/0.1/PC-Stresser-Linux64.zip)

## What is PC-Stresser?
![](https://github.com/Skipperro/PC-Stresser/blob/master/wiki/preview.gif)

PC-Stresser is a simple utility app designed to stress your PC.

Typically a stress software focuses of loading one component, ex. CPU or GPU. If you want to load both CPU and GPU you would run one app that stress CPU and one that stress GPU. This is far from ideal, because your GPU-Stressing app still requires some CPU cycles that are eaten by CPU-Stressing app. This results in one of the components, typically GPU, not being stressed to 100%

PC-Stresser works a little bit different. Instead of putting a fixed load on CPU or GPU it tries to adjust itself to find a perfect balance between the components to find a sweet-spot that will stress everything up to 100%.

To achieve this PC-Stresser renders a simple 3D scene in variable resolution - it will request more pixels if rendering is CPU-bound and less pixels if rendering is GPU-Bound. It works, because the part of rendering done on the CPU is always the same, no matter the resolution, so adjusting the resolution only changes load on the GPU. The remaining CPU-power that is not used for rendering is used to do some pointless multiplication math on the background.

This way a single app can load both components to 100% and it will always find the parameters optimal for a given PC.

![](https://github.com/Skipperro/PC-Stresser/blob/master/wiki/load.png)
