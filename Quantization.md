# Quantization

Quantization is a process of:

- Storage-optimization  
  reducing the memory footprint of the model by reducing the precision of parameters in a model  
- Compute-optimization  
  speed up the inference process by providing optimized kernels for native execution in quantized precision  

For storage-only quantization, model weights are stored at lower precision, but operations still run at the original precision.
That means weights are upcast before execution, which adds performance overhead.

> [!IMPORTANT]
> Quantization considerations

Before deciding which quantization method to use, you need to consider the following:

- Compatibility with your platform  
  Some quantization methods are not available on all platforms, see below for details  
- Performance benefits  
  Some quantization methods may provide significant performance benefits on certain platforms  
- Quality trade-offs  
  Some quantization methods may result in a loss of quality  

## Using Quantized Models

Quantization can be done in multiple ways:  

- On-the-fly by quantizing on-the-fly during model load  
  Available by selecting *settings -> quantization* for some quantization types  
  Sometimes referred to as `pre` mode  
  *This is recommended for most users!*
- By quantizing immediately after model load  
  Available by selecting *settings -> quantization* for all quantization types  
  Sometimes referred to as `post` mode  
- By simply loading a pre-quantized model  
  Quantization type will be auto-determined at the start of the load  
- During model training itself  
  Out-of-scope for this document  

## On-the-Fly Quantization  

On-the-fly quantization is available for `SDNQ`, `BitsAndBytes`, `Optimum.Quanto`, `TorchAO` and `Layerwise` quantization methods  
and can be configured in *Settings -> Quantization Settings*  

You can specify quantization for each model component:

- **Model**  
  Applies to the UNet / Transformer part of the Diffusion Models  
- **TE**  
  Applies to text-encoders  
- **LLM**  
  Applies to VLM models during captioning and interrogate and prompt enhance features  
- **Control**  
  Applies to ControlNets
- **VAE**  
  Applies to VAE, quantization of VAE module is not recommended  
  
You can mix-and-match quantization types for each model component
For example, you can use `BitsAndBytes` for the **transformer** and `Optimum.Quanto` for the **llm**

## Quantization Engines

SD.Next supports multiple quantization engines, each with multiple quantization schemes:

- `SDNQ` 19 int-based and 69 float-based quantization schemes  
- `BitsAndBytes` 3 float-based quantization schemes  
- `Optimum.Quanto` 3 int-based and 2 float-based quantization schemes  
- `TorchAO`: 4 int-based and 3 float-based quantization schemes  
- `Layerwise` 2 float8-based quantization schemes  
- `GGUF` with pre-quantized weights  

> [!IMPORTANT]
> Not all quantization engines are available on all platforms, see notes below for details!  
> Using any quantization engine for the first time may result in failure as required libraries are downloaded and installed  
> Restart SD.Next and try again if you encounter any issues  

> [!TIP]
> If you're on Windows with a compatible GPU, you may try **WSL2** for broader feature compatibility.  
> See [WSL Wiki](WSL) for more details

### SDNQ

SD.Next Quantization provides full cross-platform quantization for any device and SDNQ is the most versatile choice  

> [!NOTE]
> Advantage of **SDNQ** is that it does work on any platform with good performance and quality!  

- broad platform and GPU support  
- balanced offload and Lora support  
- quantized matmul support  
- svd quantization support  
- on-the-fly fast quantization support  
- enable in *Settings -> Quantization Settings -> SDNQ*  
- see [SDNQ Wiki](SDNQ-Quantization) for more details  

### BitsAndBytes

Typical models pre-quantized with `bitsandbytes` would have look like `*nf4.safetensors` or `*fp8.safetensors`

> [!NOTE]
> BnB supports balanced offload and fast on-the-fly quantization during load, but it is not available on all platforms.

Limitations:

- default `bitsandbytes` package only supports nVidia GPUs  
  some quantization types require newer GPU with supported CUDA ops: e.g. *nVidia Turing* GPUs or newer  
- `bitsandbytes` relies on `triton` packages which are not available on windows unless manually compiled/installed  
  without them, performance is significantly reduced  
- for nVidia: automatically installed as needed  
- for AMD/ROCm: [BitsAndBytes AMD ROCm installation guide](https://huggingface.co/docs/bitsandbytes/main/en/installation?backend=AMD+ROCm#amd-gpu)
- for Intel/IPEX: [BitsAndBytes Intel backend installation guide](https://huggingface.co/docs/bitsandbytes/main/en/installation?backend=Intel+CPU+%2B+GPU#multi-backend)  

### Optimum-Quanto

Typical models pre-quantized with `optimum.quanto` usually look like `*qint.safetensors`.

> [!NOTE]
> OQ is efficient with its qint8/qint4 quantization types, but it cannot be used with broad offloading methods

Limitations:

- requires `torch>=2.4.0`  
  if you're running older torch, you can try upgrading it or running sdnext with `--reinstall` flag  
- not compatible with balanced offload  

### TorchAO

TorchAO is available for quantization on-the-fly during model load as well as post-load quantization  
Limitations:  

- Requires `torch>=2.5.0`  
- int4 based quantization cannot be used with any offload method  

### GGUF

**GGUF** is a binary file format used to package pre-quantized models.  

**GGUF** was originally designed by the `llama.cpp` project and intended for its **GGML** runtime.  
However, without GGML, GGUF provides storage-only quantization which means that every operation needs to be upcast to current device precision before execution (typically FP16 or BF16) which comes with a significant performance overhead.

> [!WARNING]
> Right now, all popular T2I inference UIs *(SD.Next, Forge, ComfyUI, InvokeAI etc.)* are using GGUF as *storage-only* and as such usage of GGUF is not recommended!  

- `gguf` supports wide range of quantization types and is not platform or GPU dependent  
- `gguf` does not provide native GPU kernels which means that `gguf` is purely a *storage optimization*  
- `gguf` reduces model size and memory usage, but it does slow down model inference since all quantized weights are de-quantized on-the-fly  

Limitations:

- `gguf` is not compatible with model offloading as it would trigger de-quantization  
- *note*: only supported component in `gguf` binary format is UNET/Transformer  
  you cannot load all-in-one single-file GGUF model

## Benchmarks

Comparing performance of different quantization methods on the FLUX.1-Dev model.
This is a quick overview, not a comprehensive benchmark.

### Environment

> model==FLUX.1-Dev  
> gpu==nVidia RTX4090  
> torch==2.7.1  
> dtype==auto  
> attention==sdpa  
> offload==balanced
> sampler==FlowMatchEulerDiscreteScheduler  
> resolution=1024x1024  
> steps==20  
> batch==1  

| Engine    | DType    | It/s | Note                              |
| --------- | -------- | ---- | --------------------------------- |
| Torch     | Float16  | 0.68 |                                   |
| Torch     | BFloat16 | 0.68 | Default                           |
| BnB       | NF4      | 1.48 |                                   |
| BnB       | FP8      | 1.42 |                                   |
| SDNQ      | INT8     | 1.33 |                                   |
| SDNQ      | INT8     | 1.44 | Dequantize using torch.compile    |
| SDNQ      | INT8     | 2.08 | Dequantize & MatMul               |
| SDNQ      | FP8 E4M  | 1.33 |                                   |
| SDNQ      | FP8 E4M  | 1.44 | Dequantize using torch.compile    |
| SDNQ      | FP8 E4M  | 1.88 | Dequantize & MatMul               |
| SDNQ      | INT7     | 1.10 |                                   |
| SDNQ      | INT7     | 1.37 | Dequantize using torch.compile    |
| SDNQ      | INT7     | 1.96 | Dequantize & MatMul               |
| SDNQ      | INT6     | 1.16 |                                   |
| SDNQ      | INT6     | 1.42 | Dequantize using torch.compile    |
| SDNQ      | INT6     | 2.04 | Dequantize & MatMul               |
| SDNQ      | INT5     | 1.14 |                                   |
| SDNQ      | INT5     | 1.42 | Dequantize using torch.compile    |
| SDNQ      | INT5     | 2.04 | Dequantize & MatMul               |
| SDNQ      | UINT4    | 1.28 |                                   |
| SDNQ      | UINT4    | 1.48 | Dequantize using torch.compile    |
| SDNQ      | UINT3    | 1.20 |                                   |
| SDNQ      | UINT3    | 1.42 | Dequantize using torch.compile    |
| Quanto    | INT8     | 1.23 | offload=model                     |
| TorchAO   | INT8     | 0.65 | Weights-only                      |
| TorchAO   | INT8     | 1.20 | Weights-only & offload=model      |
| Layerwise | FP8 E4M  | 1.37 |                                   |
| SVDQuant  | INT4     | 4.75 | Nunchaku pre-compiled             |
| SVDQuant  | INT4     | 5.65 | Nunchaku pre-compiled + attention |


## Recommendations  

`SDNQ` is the best fully cross-platform option and brings good memory savings with optional compute optimizations using Triton  

### Other Options

For CUDA environments  
`BitsAndBytes` is another versatile option and `nf4` is an efficient quantization type from both memory and compute perspective  

For ROCm, ZLUDA or IPEX environments  
`Optimum.Quanto` is another option if the model fits in VRAM, either with **Model offload** or with no offload, since it is not compatible with default **Balanced offload**.  

### Errors

> [!CAUTION]
> Using incompatible configurations will result in errors during model load:

- BitsAndBytes nf4 quantization is not compatible with sequential offload  
  > Error: `Blockwise quantization only supports 16/32-bit floats`  
- Quanto qint quantization is not compatible with balanced offload  
  > Error: `QBytesTensor.__new__() missing 5 required positional arguments`  
- Quanto qint quantization is not compatible with sequential offload  
  > Error: `Expected all tensors to be on the same device`  

## Triton

Many quantization schemes rely on the [Triton](https://github.com/triton-lang/triton/) compiler for Torch, which is not available on all platforms.
If installation fails, try building `triton` from source or using a prebuilt wheel.

### Triton for Windows

A Triton fork is available for Windows and can be installed on Nvidia GPUs.  
Open a CMD window from your SD.Next installation folder and install Triton Windows with these commands:

```shell
venv\Scripts\activate
pip install triton-windows
```
