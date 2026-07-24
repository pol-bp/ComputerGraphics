<h1 align="center">Advanced Computer Graphics</h1>

<p align="center">
  <b>Physically-based ray tracing and real-time volumetric rendering</b><br>
  C++ · OpenGL · GLSL · CMake
</p>

<p align="center">
  <img src="assets/banner.jpg" alt="Renders produced with the framework" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white">
  <img src="https://img.shields.io/badge/OpenGL-GLSL-5586A4?logo=opengl&logoColor=white">
  <img src="https://img.shields.io/badge/build-CMake-064F8C?logo=cmake&logoColor=white">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey">
</p>

---

## Overview

Coursework for the **Advanced Computer Graphics** course at *Universitat Pompeu Fabra* (Audiovisual Systems Engineering). The project builds a rendering engine in two stages, going from a naive camera-ray tracer all the way to a full volumetric renderer with multiple scattering.

| | |
|---|---|
| **Part I — Offline ray tracer** | Whitted integrator, reflection & refraction, Monte Carlo global illumination, path tracing and Next Event Estimation. |
| **Part II — Real-time volumetric renderer** | Ray marching through participating media in GLSL: absorption, emission, in-scattering and anisotropic phase functions on real `.vdb` volume data. |

> **Attribution.** The base framework (window, scene graph, mesh loading, ImGui integration) is provided by the [UPF GTI research group](https://github.com/upf-gti). Everything described under *What is implemented here* is our own work: integrators, materials, shaders and the volume rendering pipeline.

---

## Part I — Offline Ray Tracer

### 1. Camera rays and debug shaders

The first shaders validate ray generation and intersection before any lighting is involved.

| Pixel-space gradient | Intersection test | Depth shader | Normal shader |
|:---:|:---:|:---:|:---:|
| <img src="assets/01-uv-gradient.jpg" width="220"> | <img src="assets/02-intersection.jpg" width="220"> | <img src="assets/03-depth-shader.jpg" width="220"> | <img src="assets/04-normal-shader.jpg" width="220"> |
| `color = (x/w, y/h, 0)` | Hit ⇒ red, miss ⇒ black | `c = max(1 − d/d_max, 0)` | `color = (n + 1)/2` |

### 2. Whitted integrator

A recursive integrator handling opaque, perfectly specular and transmissive materials.

- **Phong materials** — direct illumination from point lights with an explicit shadow-ray occlusion test, plus a configurable ambient term.
- **Perfect mirrors** — the reflected direction is computed and `computeColor()` is re-launched recursively from the hit point.
- **Transmissive materials** — Snell's law refraction with a relative index of refraction of ≈0.7 (glass). Rays are traced through both surfaces of the object, and **total internal reflection** is detected and handled as a perfect reflection when the incidence angle exceeds the critical angle.

| Point light, no ambient | With ambient term | Specular reflection | Refraction (glass) |
|:---:|:---:|:---:|:---:|
| <img src="assets/05-whitted-no-ambient.jpg" width="220"> | <img src="assets/06-whitted-ambient.jpg" width="220"> | <img src="assets/07-specular-mirror.jpg" width="220"> | <img src="assets/08-transmissive-glass.jpg" width="220"> |

### 3. Global illumination

Direct lighting is upgraded from a point light to an **area light**, which requires Monte Carlo integration. Four integrators were implemented and compared:

<table>
<tr>
<td width="25%" align="center"><img src="assets/09-hemispherical-di.jpg"><br><b>Hemispherical DI</b></td>
<td width="25%" align="center"><img src="assets/10-area-di.jpg"><br><b>Area-sampled DI</b></td>
<td width="25%" align="center"><img src="assets/11-pure-path-tracing.jpg"><br><b>Pure path tracing</b></td>
<td width="25%" align="center"><img src="assets/12-next-event-estimation.jpg"><br><b>Next Event Estimation</b></td>
</tr>
</table>

- **Hemispherical direct illumination** — *N* secondary rays are sampled uniformly over the hemisphere around the surface normal and averaged. Rays that reach the emitter contribute its radiance; rays that hit geometry contribute zero. Simple, but noisy.
- **Area direct illumination** — instead of sampling blindly, directions are sampled towards random points *on the light surface* and tested for occlusion. This removes most of the variance and produces correct **soft shadows** in the penumbra, where only part of the emitter is visible.
- **Pure path tracing** — recursive hemisphere sampling up to *N* bounces, weighting each bounce's contribution so that distant bounces influence the final radiance less than the first one. Produces true colour bleeding instead of a constant ambient fudge.
- **Next Event Estimation** — combines emitted + direct + indirect radiance at every vertex of the path: direct light is estimated by explicit light sampling (as in area DI) while an additional bounce is traced for the indirect term, recursively up to `MaxDepth`. Clearly the least noisy result for the same sample count.

Also implemented: an **energy-conserving Phong BRDF** with the normalisation factor applied in `getReflectance()`, replacing the naive formulation.

---

## Part II — Real-Time Volumetric Renderer

The second half moves to the GPU. A `VolumeNode` / `VolumeMaterial` pair extends the scene graph, and all the physics happens in a **fragment shader** that ray-marches through the volume's bounding box.

### 4. Absorption — Beer–Lambert

Transmittance along a ray segment is `T(ta, tb) = e^(−τ)`.

- **Homogeneous media** — a constant absorption coefficient gives a closed-form solution, modulated by the background colour.
- **Heterogeneous media** — the optical thickness `τ` is accumulated **step by step along the ray** as a Riemann sum, with the local density driven by a procedural noise function. Noise amplitude and octaves are exposed in the GUI.

| Homogeneous absorption | Heterogeneous absorption (noise-driven density) |
|:---:|:---:|
| <img src="assets/13-homogeneous-absorption.jpg" width="380"> | <img src="assets/14-heterogeneous-absorption.jpg" width="380"> |

### 5. Emission–absorption

An emissive term is added so the medium radiates its own light. The radiance reaching the camera is the integral of emission weighted by the transmittance from the sample point to the eye, again approximated as a Riemann sum over the marching steps.

<p align="center"><img src="assets/15-emission-absorption.jpg" width="480"></p>

### 6. Full volume rendering: in-scattering

The `full_model_volume` shader loads real volumetric datasets and solves the full volume rendering equation.

- **VDB loading** — density fields are read from `.vdb` files with **easyVDB** and uploaded as a 3D texture, sampled in the shader exactly where procedural noise was sampled before. The test asset is the classic Stanford bunny as a density cloud.
- **In-scattering** — at every marching step a **secondary ray is traced towards the light** to accumulate the transmittance between the sample and the emitter. The resulting in-scattered radiance, weighted by the scattering coefficient, is added into the main Riemann sum.

| VDB density field loaded | Lit scene | Scattering, light on one side | Scattering, light repositioned |
|:---:|:---:|:---:|:---:|
| <img src="assets/16-vdb-bunny.jpg" width="220"> | <img src="assets/17-scene-light.jpg" width="220"> | <img src="assets/18-scattering-a.jpg" width="220"> | <img src="assets/19-scattering-b.jpg" width="220"> |

### 7. Henyey–Greenstein phase function

Real media do not scatter light uniformly. The **Henyey–Greenstein** phase function introduces an anisotropy parameter `g ∈ [−1, 1]`: negative values favour back-scattering, `g = 0` is isotropic, and positive values concentrate light forward through the medium.

| `g = −0.93` (back-scattering) | `g = 0` (isotropic) | `g = 0.93` (forward scattering) |
|:---:|:---:|:---:|
| <img src="assets/20-phase-g-neg093.jpg" width="280"> | <img src="assets/21-phase-g-0.jpg" width="280"> | <img src="assets/22-phase-g-pos093.jpg" width="280"> |

---

## Interactive controls

Every physical parameter is wired into an **ImGui** panel for live experimentation without recompiling:

- Absorption coefficient, scattering coefficient and medium colour
- Background colour
- Noise amplitude and number of octaves (heterogeneous mode)
- Homogeneous ⇄ heterogeneous toggle · absorption ⇄ emission–absorption ⇄ full model
- Light position and intensity · phase anisotropy `g`

---

## Build

Requires **CMake** and a C++ toolchain. The build is cross-platform.

```bash
git clone --recurse-submodules -j8 <repo-url>
cd <repo>
mkdir build && cd build
```

| Platform | Configure | Then |
|---|---|---|
| **Windows** | `cmake ..` | Open the generated `.sln` in Visual Studio (needs the *Desktop development with C++* workload) |
| **macOS** | `cmake -G "Xcode" ..` | Open the generated Xcode project |
| **Linux** | `cmake ..` | `make -j8` |

Linux dependencies:

```bash
sudo apt install cmake build-essential
sudo apt install -y libglu1-mesa-dev freeglut3-dev mesa-common-dev libgl1-mesa-dev
```

<details>
<summary><b>Troubleshooting</b></summary>

**Windows — “The C compiler is not able to compile a simple test program”**
Usually caused by a path that is too long. Clone into a shallower directory, or add this as the second line of `CMakeLists.txt`:

```cmake
set(CMAKE_TRY_COMPILE_TARGET_TYPE "STATIC_LIBRARY")
```

**macOS — CMake errors**

```bash
sudo xcode-select --reset
```

If the compilers are not found, locate them and pass them explicitly:

```bash
xcrun -find c++
xcrun -find cc
cmake -D CMAKE_C_COMPILER="<path>" -D CMAKE_CXX_COMPILER="<path>" -G Xcode ..
```

**macOS — asset paths**
Xcode may fail to find the assets. Change `"res/meshes/sphere.obj"` to `"../../res/meshes/sphere.obj"`.

**VS Code (any platform)**
Install the `C/C++`, `C/C++ Extension Pack`, `CMake Tools` extensions, open the folder containing `CMakeLists.txt`, then configure and build from the CMake tab.

</details>

---

## Known limitations

- **Next Event Estimation is only implemented for Phong materials.** Extending it to mirror and transmissive surfaces was attempted but not completed — specular paths need a separate treatment, since sampling the light directly from a perfectly specular vertex has zero probability of contributing.
- The offline integrators are CPU-bound and unoptimised (no acceleration structure, no importance sampling of the BRDF), so high sample counts are slow.
- Volume rendering uses single scattering only; multiple scattering inside the medium is not simulated.

---

## Credits

- Base framework: [UPF GTI](https://github.com/upf-gti)
- VDB loading: [easyVDB](https://github.com/upf-gti/easyVDB)
- GUI: [Dear ImGui](https://github.com/ocornut/imgui)

Developed by **Guillem Pons Polo** and **Pol Brugarolas Pérez** for the Advanced Computer Graphics course, Universitat Pompeu Fabra.
