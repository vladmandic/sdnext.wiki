![Last update](https://img.shields.io/github/last-commit/vladmandic/sdnext?svg=true)
![License](https://img.shields.io/github/license/vladmandic/sdnext?svg=true)
[![Discord](https://img.shields.io/discord/1101998836328697867?logo=Discord&svg=true)](https://discord.gg/VjvR2tabEX)
[![Sponsors](https://img.shields.io/static/v1?label=Sponsor&message=%E2%9D%A4&logo=GitHub&color=%23fe8e86)](https://github.com/sponsors/vladmandic)

# Welcome to SD.Next

## SD.Next: All-in-one WebUI for AI generative image and video creation

<div align="center">
<img src="https://github.com/vladmandic/sdnext/raw/dev/ui/assets/logo-transparent.png" width=320 alt="SD.Next">
</div>

## Step 1: Installation

- Get started with **SD.Next** by following the [Installation instructions](Installation)  
- For more details, check out [Advanced installation](Advanced-Install) guide and [Update and Branches](Update) guide  
- List and explanation of [Command line arguments](CLI-Arguments)
- Install walkthrough [Video](https://www.youtube.com/watch?v=nWTnTyFTuAs)

> [!NOTE]
> And for platform specific information, check out  
> [WSL](WSL) | [Intel Arc](Intel-ARC) | [DirectML](DirectML) | [OpenVINO](OpenVINO) | [ONNX & Olive](ONNX-Runtime) | [ZLUDA](ZLUDA) | [Vulkan](Vulkan) | [AMD ROCm](AMD-ROCm) | [MacOS](MacOS-Python) | [nVidia](nVidia) | [Docker](Docker)

> [!TIP]
> If you run into issues, check out [FAQ](FAQ) as well as [Troubleshooting](Troubleshooting) and [Debugging](Debug) guides  

## Step 2: Experiment

SD.Next supports broad range of models: [Supported models](Model-Support) and [Model specs](Models)  

A good starting point is to use built-in Reference model list which includes a variety of models that will be auto-downloaded and configured on first access.

Additionally, you can either download your own models or use built-in [CivitAI](https://civitai.com/models) and [HuggingFace](https://huggingface.co/models?pipeline_tag=text-to-image&sort=trending) models downloader.

> [!TIP]
> For additional model-specific information, check out  
> [Stable Diffusion XL](SD-XL) | [Stable Diffusion 3.x](SD3) | [Stable Cascade](Stable-Cascade) | [FLUX.1](FLUX) | [HiDream](HiDream) | [LCM](Using-LCM)

## Step 3: Learn more

### Guides and tutorials

- [Getting started](Getting-Started)  
- Overview of main [features](Features)  
- Frequently Asked Questions [FAQ](FAQ)  
- [Prompting](Prompting): what is the syntax and how to get the best results  
- [Parameters](Parameters): list and explanation of all parameters  
- [Scheduler](Scheduler): queue generation tasks and keep working while they run in the background  
- [Schedulers](Schedulers): list, explanation and capabilities of all schedulers  
- [Prompt enhancement](Prompt-Enhance): use LLM to automatically enhance your prompts  
- Networks interface [overview](Networks) and [search](Networks-Search)  
- What is [LoRA](LoRA) and how to use it  
- [Control](Control-HowTo) how-to, [settings](Control-Settings) and [technical](Control-Technical): what is it and how to use it  
- [Detailer](Detailer) guide: how to use it
- [Styles](Styles) guide: how to use them  
- [Wildcards](Wildcards) how-to: use them to your advantage  
- [Outpainting](Outpaint) step-by-step  
- [Reprocess](Reprocess) workflow: why and how to use it  
- [XYZ grid](XYZ-Grid) how-to: expertiment with different parameters  
- [Image processing](Process) overview: postprocess your existing images  
- [Image captioning and interrogation](Caption) overview: caption and interrogate your existing images  
- What is [CLiP skip](CLiP-Skip) and how to use it  
- Intro to [IP Adapters](IPAdapter): image guidance  
- Work with [Models](Models-Tab): validate, convert, download, etc.  
- Supported [Video](Video) models: recommendations and limitations  
- Adding nudity detection and censorship with [NudeNet](NudeNet)  
- Overview of built-in [scripts](Scripts) that provide additional functionality  

### Advanced model handling

Some models may require additional access checks before they can be used: [Gated access](Gated)  
Learn how to optimize your environment: [Performance tuning](Performance-Tuning)

Manage your resources better:

- [Custom Loader](Loader)  
  how to load any known model with custom components  
- [Memory Offloading](Offload)  
  includes performance notes for different offload options  
- [Model Quantization](Quantization)  
- [Variational Autoencoder](VAE)  
- [Nunchaku](Nunchaku) how to use for faster inference  

Plus a collection of [Benchmarks](Benchmark) showing what to expect with different compile and device settings.

### User interface

- [Enso](Enso): alternative React-based UI with infinite canvas workspace *(work-in-progress)*
- Changing look & feel using [Themes](Themes)
- [Localization](Dev-Locale) information
- List of [Keyboard shortcuts](Hotkeys)

### Behind-the-scenes

If you want to use SD.Next via API or CLI:

- [Tools examples](CLI-Tools)

To understand how Stable Diffusion works:

- [Diffusion Pipeline: How it Works](SD-Pipeline-How-it-Works)  
- [List of Training Methods](SD-Training-Methods)  

And dig deep with advanced [Profiling](Profiling) how-to  

## Step 4: Contribute

Whether you're fixing a bug, adding a new feature, creating an extension, doing UI design, or improving documentation, you'll find everything you need to get started here:

- [Development Home](Dev-Home)
