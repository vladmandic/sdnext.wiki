# Vulkan

**Vulkan** is a cross-platform 3D graphics and computing API by the Khronos Group,
supported by virtually all modern GPUs from nVidia, AMD, and Intel on both *Windows* and *Linux*.

SD.Next can use the Vulkan compute backend through
[**torchvulkan**](https://github.com/zainsharief/torchvulkan), which brings PyTorch
operations to GPUs that have a Vulkan driver installed. This is useful when the
primary backends (CUDA, ROCm, XPU) are not available for your hardware or driver.

> [!NOTE]
> The Vulkan backend is not autodetected. It must be explicitly selected on first startup.

## Requirements

- Any GPU with a working Vulkan driver
  (nVidia, AMD, Intel; discrete or integrated GPU)
- Vulkan SDK is not required, only a GPU driver with Vulkan support

## Running SD.Next with Vulkan

### Windows

```bash
webui.bat --use-vulkan
```

### Linux

```bash
./webui.sh --use-vulkan
```

The first launch with `--use-vulkan` installs the `torchvulkan` package and sets
up the environment.

> [!TIP]
> If SD.Next was previously installed with a different backend, add `--reinstall`
> to force re-detection of the compute backend:
>
> ```bash
> webui.bat --use-vulkan --reinstall
> ```

Alternatively, the backend can be selected with the environment variable:

```bash
set SD_USEVULKAN=True   # Windows
export SD_USEVULKAN=True # Linux
```

## Selecting a device

By default the first Vulkan device is used. To select a specific device, use the
`--device-id` argument:

```bash
./webui.sh --use-vulkan --device-id 1
```

When active, the backend device string is `vulkan` (for example `vulkan:1`), visible in the startup logs.

## Limitations

- The Vulkan backend is secondary to the primary backends (CUDA, ROCm, XPU) and may be slower.
- Not all PyTorch operations and features are accelerated on Vulkan; some may fall back or be unsupported.
- Models that require bfloat16 (bf16) only run when the GPU reports bf16 support.
- For the current state of features on Vulkan, see the
  [Stability Matrix](Stability-Matrix) page.

## See also

- [Platforms](Platforms) platform overview
- [Installation](Installation) general installation guide
- [nVidia CUDA](nVidia) | [AMD ROCm](AMD-ROCm) | [Intel ARC](Intel-ARC) primary backends