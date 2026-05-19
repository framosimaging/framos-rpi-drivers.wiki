## Supported sensors, platforms & related FPAs, GMSL

Supported FPA on Raspberry Pi 5: **FPA-A/P22**

| Framos Sensor module  |       Raspberry Pi 5      | GMSL supported |
|-----------------------|---------------------------|----------------|
| IMX662                |             +             |        +       |
| IMX676                |             +             |        +       |
| IMX678                |             +             |        +       |
| IMX900                |             +             |        +       |

## Driver features

|Supported Features           |IMX662|IMX676|IMX678|IMX900|
|-----------------------------|------|------|------|------|
|Gain(Analog/Digital)         |+     |+     |+     |+     |
|Conversion gain              |+     |+     |+     |+     |
|Frame Rate                   |+     |+     |+     |+     |
|Exposure                     |+     |+     |+     |+     |
|Black Level                  |+     |+     |+     |+     |
|Test Pattern                 |+     |+     |+     |+     |
|Data Rate                    |+     |+     |+     |+     |
|Flip/Mirror                  |+     |+     |+     |-     |
|Master/Master Synchronization|+     |+     |+     |/     |
|Master/Slave Synchronization |+     |+     |+     |+     |
|*Fast Trigger Mode           |/     |/     |/     |+     |
|*Sequential Trigger Mode     |/     |/     |/     |+     |
|HDR                          |-     |-     |-     |-     |
|Conversion gain              |+     |+     |+     |+     |


**+** supported on sensor and implemented in driver

**-** supported on sensor but not implemented in driver

**/** not supported on sensor

*Fast Trigger Mode & *Sequential Trigger Mode - require an external XTRIG signal from, for example, a function generator, etc


## Implemented resolutions, frame rate, number of MIPI CSI lanes and bpp


**IMX662**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- |
| 0    | 1920x1080  | CROP            | 97.83            | 65.22            |
| 1    | 1280x720   | CROP            | 142.41           | 94.94            |
| 2    | 640x480    | CROP            | 204.55           | 136.36           |
| 3    | 968x550    | BINNING H2V2	  | -                | 64.10            |


**IMX676**

| MODE | RESOLUTION | MOD-DESCRIPTION       | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------------- | ---------------- | ---------------- |
| 0    | 3552x3556  | FULL_PIX              | 16.29            | 16.29            |
| 1    | 3552x2160  | CROP                  | 26.49            | 26.49            |
| 2    | 1776x1778  | BINNING H2V2          | -                | 32.59            |
| 3    | 1768x1080  | BINNING H2V2 + CROP   | -                | 52.97            |


**IMX678**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- |
| 0    | 3856x2180  | FULL_PIX        | 30.00            | 30.00            |
| 1    | 2608x1964  | CROP            | 55.31            | 55.31            |
| 2    | 1920x1080  | CROP            | 117.39           | 97.83            |
| 3    | 1928x1090  | BINNING H2V2    | -                | 60.00            |

**IMX900**

| MODE | RESOLUTION | MOD-DESCRIPTION              | FPS - 4lane/8b  | FPS - 4lane/10b | FPS - 4lane/12b |
| ---- | ---------- | ---------------------------- | --------------- | --------------- | --------------- |
| 0    | 2064x1552  | FULL-PIX                     | 104.35          | 87.17           | 72.07           |
| 1    | 1920x1080  | CROP                         | 143.60          | 155.15          | 100.02          |
| 2    | 1032x776   | SUBSAMPLING 1/2 (COLOR)      | 229.54          | 215.85          | 136.61          |
| 3    | 1032x776   | SUBSAMPLING 1/2 (MONOCHROME) | 303.90          | 330.52          | 249.43          |
| 4    | 2064x154   | SUBSAMPLING 1/10             | 587.03          | 518.46          | 452.50          |
| 5    | 1024x720   | BINNING + CROP (MONOCHROME)  | 321.60          | 349.34          | 264.61          |

## Known limitations and issues

- When two cameras are connected some booting problems may occur, this is often related to monitor
back powering the board via HDMI cable. In that case as a workaround you may connect the monitor after boot.
- 4-lane MIPI CSI-2 limited to 1.5Gbps/lane
- ISP-FE is limited to 400 Mpix/s
- libcamera does not support mixed Bayer pixel format modes
   - For example, the full-pixel mode uses the RGGB Bayer pattern, while the subsampling mode uses the GBRG pattern. Switching between modes causes a libcamera error
   - Affected sensors: IMX900 (COLOR)
   - Workaround: For mode 0 & 1 on IMX900, start stream with --vflip option
- Cross compilation is not supported on Compute module so please use target build.

## Notes
- 2-lane mode not implemented in driver and device tree
- Starting from kernel 6.12.47, cross-compiling rebuilds and replaces the kernel Image.