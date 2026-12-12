# Models

List of popular text-to-image generative models with key parameters and architecture overviews.

| Publisher | Model | Version | Size | Diffusion Architecture | Model Params | Text Encoder(s) | TE Params | Auto Encoder | License | Release date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| StabilityAI | Stable Diffusion | 1.5 | 2.28GB | UNet | 0.86B | CLiP ViT-L | 0.12B | VAE | OpenRAIL | 2022 October |
| StabilityAI | Stable Diffusion | [2.1 Base](https://github.com/Stability-AI/stablediffusion/) | 2.58GB | UNet | 0.86B | CLiP ViT-H | 0.34B | VAE | OpenRAIL | 2022 December |
| StabilityAI | Stable Diffusion | [XL](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | 6.94GB | UNet | 2.56B | CLiP ViT-L + ViT+G | 0.12B + 0.69B | SDXL | OpenRAIL | 2023 July |
| StabilityAI | Stable Diffusion | [3.0 Medium](https://huggingface.co/stabilityai/stable-diffusion-3-medium-diffusers) | 15.14GB | MMDiT | 2.0B | CLiP ViT-L + ViT+G + T5-XXL | 0.12B + 0.69B + 4.76B | 16ch VAE | [Proprietary](https://huggingface.co/stabilityai/stable-diffusion-3-medium-diffusers/blob/main/LICENSE) | 2024 June |
| StabilityAI | Stable Diffusion | [3.5 Medium](https://huggingface.co/stabilityai/stable-diffusion-3.5-medium) | 15.89GB | MMDiT | 2.25B | CLiP ViT-L + ViT+G + T5-XXL | 0.12B + 0.69B + 4.76B | 16ch VAE | [Proprietary](https://huggingface.co/stabilityai/stable-diffusion-3.5-medium/blob/main/LICENSE.md) | 2024 October |
| StabilityAI | Stable Diffusion | [3.5 Large](https://huggingface.co/stabilityai/stable-diffusion-3.5-large) | 26.98GB | MMDiT | 8.05B | CLiP ViT-L + ViT+G + T5-XXL | 0.12B + 0.69B + 4.76B | 16ch VAE | [Proprietary](https://huggingface.co/stabilityai/stable-diffusion-3.5-large/blob/main/LICENSE.md) | 2024 October |
| StabilityAI | Stable Cascade | [Medium](https://github.com/Stability-AI/StableCascade) | 11.82GB | Multi-stage UNet | 1.56B + 3.6B | CLiP ViT-G | 0.69B | 42x VQE | [Proprietary](https://github.com/Stability-AI/StableCascade/blob/master/WEIGHTS_LICENSE) | 2024 February |
| StabilityAI | Stable Cascade | [Lite](https://github.com/Stability-AI/StableCascade) | 4.97GB | Multi-stage UNet | 0.7B + 1.0B | CLiP ViT-G | 0.69B | 42x VQE | [Proprietary](https://github.com/Stability-AI/StableCascade/blob/master/WEIGHTS_LICENSE) | 2024 February |
| Black Forest Labs | Flux | [1 Schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell) | 32.93GB | MMDiT | 11.9B | CLiP ViT-L + T5-XXL | 0.12B + 4.76B | Flux | Apache 2.0 | 2024 August |
| Black Forest Labs | Flux | [1 Dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) | 32.93GB | MMDiT | 11.9B | CLiP ViT-L + T5-XXL | 0.12B + 4.76B | Flux | [Proprietary](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/LICENSE.md) | 2024 August |
| Black Forest Labs | Flux | [1 Kontext-Dev](https://huggingface.co/black-forest-labs/FLUX.1-Kontext-dev) | 32.93GB | MMDiT | 11.9B | CLiP ViT-L + T5-XXL | 0.12B + 4.76B | Flux | [Proprietary](https://huggingface.co/black-forest-labs/FLUX.1-Kontext-dev/blob/main/LICENSE.md) | 2025 June |
| Black Forest Labs | Flux | [1 Krea-Dev](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev) | 32.93GB | MMDiT | 11.9B | CLiP ViT-L + T5-XXL | 0.12B + 4.76B | Flux | [Proprietary](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev/blob/main/LICENSE.md) | 2025 July |
| Black Forest Labs | Flux | [2 Dev](https://huggingface.co/black-forest-labs/FLUX.2-dev) | 114GB | MMDiT | 32B | Mistral Small 3.2-2506 | 24B | Flux 2 | [Proprietary](https://huggingface.co/black-forest-labs/FLUX.2-dev/blob/main/LICENSE.md) | 2025 November |
| Black Forest Labs | Flux | [2 Klein 9B](https://huggingface.co/black-forest-labs/FLUX.2-klein-9B) | 34.7GB | MMDiT | 9B | Qwen3-8B | 8B | Flux 2 | [Proprietary](https://huggingface.co/black-forest-labs/FLUX.2-klein-9B/blob/main/LICENSE.md) | 2026 January |
| Black Forest Labs | Flux | [2 Klein Base 9B](https://huggingface.co/black-forest-labs/FLUX.2-klein-base-9B) | 34.7GB | MMDiT | 9B | Qwen3-8B | 8B | Flux 2 | [Proprietary](https://huggingface.co/black-forest-labs/FLUX.2-klein-base-9B/blob/main/LICENSE.md) | 2026 January |
| Black Forest Labs | Flux | [2 Klein 4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) | 16GB | MMDiT | 4B | Qwen3-4B | 4B | Flux 2 | Apache 2.0 | 2026 January |
| Black Forest Labs | Flux | [2 Klein Base 4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-base-4B) | 16GB | MMDiT | 4B | Qwen3-4B | 4B | Flux 2 | Apache 2.0 | 2026 January |
| vivo | [BluePixel](https://huggingface.co/openvivo/BluePixel-Turbo) | Turbo | 36.31GB | MMDiT | 9B | Qwen3-8B | 8B | DCAE-F64 | [FLUX Non-Commercial](https://huggingface.co/openvivo/BluePixel-Turbo/blob/main/LICENSE.md) | 2026 November |
| lodestones | Chroma | [48](https://huggingface.co/lodestones/Chroma) | 26.84GB | MMDiT | 8.9B | T5-XXL | 4.76B | Flux | Apache 2.0 | 2025 July |
| lodestones | Chroma | [1 HD](https://huggingface.co/lodestones/Chroma1-HD) | 26.84GB | MMDiT | 8.9B | T5-XXL | 4.76B | Flux | Apache 2.0 | 2025 July |
| lodestones | Chroma | [1 Base](https://huggingface.co/lodestones/Chroma1-Base) | 26.84GB | MMDiT | 8.9B | T5-XXL | 4.76B | Flux | Apache 2.0 | 2025 July |
| lodestones | Chroma | [1 Flash](https://huggingface.co/lodestones/Chroma1-Flash) | 26.84GB | MMDiT | 8.9B | T5-XXL | 4.76B | Flux | Apache 2.0 | 2025 July |
| lodestones | [Zeta-Chroma](https://huggingface.co/lodestones/Zeta-Chroma) | | 20.5GB | S3-DiT | 6.5B | Qwen3-4B | 4B | None | Apache 2.0 | 2026 April |
| Ostris | Flex | [1 Alpha](https://huggingface.co/ostris/Flex.1-alpha) | 25.65GB | MMDiT | 8.16B | CLiP ViT-L + T5-XXL | 0.12B + 2.95B | Flux | Apache 2.0 | 2025 January |
| Ostris | Flex | [2 Preview](https://huggingface.co/ostris/Flex.2-preview) | 25.65GB | MMDiT | 8.16B | CLiP ViT-L + T5-XXL | 0.12B + 2.95B | Flux | Apache 2.0 | 2025 April |
| FreePik | [F-Lite](https://huggingface.co/Freepik/F-Lite) | | 19.81GB | DiT | 9.8B | T5-XXL | 2.95B | Flux | OpenRAIL | 2025 May |
| FreePik | F-Lite | [Texture](https://huggingface.co/Freepik/F-Lite-Texture) | 19.81GB | DiT | 9.8B | T5-XXL | 2.95B | Flux | OpenRAIL | 2025 May |
| FreePik | F-Lite | [7B](https://huggingface.co/Freepik/F-Lite-7B) | 13.89GB | DiT | 6.9B | T5-XXL | 2.95B | Flux | OpenRAIL | 2025 May |
| NVLabs | Sana | 1.5 1.6B | 9.49GB | DiT | 1.60B | Gemma2 | 2.61B | DC-AE | [Proprietary](https://huggingface.co/Efficient-Large-Model/SANA1.5_4.8B_1024px_diffusers/blob/main/LICENSE.txt) | 2025 March |
| NVLabs | Sana | 1.5 4.8B | 15.58GB | DiT | 4.72B | Gemma2 | 2.61B | DC-AE | [Proprietary](https://huggingface.co/Efficient-Large-Model/SANA1.5_4.8B_1024px_diffusers/blob/main/LICENSE.txt) | 2025 March |
| NVLabs | Sana | [1.0 1600M](https://huggingface.co/Efficient-Large-Model/Sana_1600M_1024px) | 12.63GB | DiT | 1.60B | Gemma2 | 2.61B | DC-AE | [Proprietary](https://huggingface.co/Efficient-Large-Model/Sana_1600M_1024px/blob/main/LICENSE.txt) | 2024 November |
| NVLabs | Sana | [1.0 600M](https://huggingface.co/Efficient-Large-Model/Sana_600M_1024px) | 7.51GB | DiT | 0.59B | Gemma2 | 2.61B | DC-AE | [Proprietary](https://huggingface.co/Efficient-Large-Model/Sana_600M_1024px/blob/main/LICENSE.txt) | 2024 November |
| nVidia | Cosmos-Predict2 T2I | [2B](https://huggingface.co/nvidia/Cosmos-Predict2-2B-Text2Image) | 13.32GB | DiT | 1.96B | T5-XXL | 4.86 | Wan | [Proprietary](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) | 2025 June |
| nVidia | Cosmos-Predict2 T2I | [14B](https://huggingface.co/nvidia/Cosmos-Predict2-14B-Text2Image) | 37.36GB | DiT | 14.26B | T5-XXL | 4.86 | Wan | [Proprietary](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) | 2025 June |
| FAL | AuraFlow | [0.2](https://huggingface.co/fal/AuraFlow-v0.2) | 31.90GB | MMDiT | 6.8B | UMT5 | 12.1B | SDXL | Apache 2.0 | 2024 July |
| FAL | AuraFlow | [0.3](https://huggingface.co/fal/AuraFlow-v0.3) | 31.90GB | MMDiT | 6.8B | UMT5 | 12.1B | SDXL | Apache 2.0 | 2024 August |
| AlphaVLLM | Lumina | [Next SFT](https://huggingface.co/Alpha-VLLM/Lumina-Next-SFT-diffusers) | 8.67GB | NextDiT | 1.7B | Gemma | 2.5B | SDXL | Apache 2.0 | 2024 June |
| AlphaVLLM | Lumina | [2](https://huggingface.co/Alpha-VLLM/Lumina-Image-2.0) | 20.75GB | NextDiT | 2.61B | Gemma-2 | 2.61B | Flux | Apache 2.0 | 2025 January |
| AlphaVLLM | [Lumina-DiMOO](https://huggingface.co/Alpha-VLLM/Lumina-DiMOO) | | 17.1GB | Diffusion MLLM | 8B | None | - | VQ | Apache 2.0 | 2025 September |
| PixArt | Alpha | [XL 2 Large](https://huggingface.co/PixArt-alpha/PixArt-XL-2-1024-MS) | 21.3GB | DiT | 0.61B | T5-XXL | 4.76B | VAE | OpenRAIL | 2023 November |
| PixArt | Sigma | [XL 2 Medium 1024](https://huggingface.co/PixArt-alpha/PixArt-Sigma-XL-2-1024-MS) | 21.3GB | DiT | 0.61B | T5-XXL | 4.76B | VAE | OpenRAIL | 2024 April |
| Segmind | [SSD-1B](https://huggingface.co/segmind/SSD-1B) | | 8.72GB | UNet | 1.33B | CLiP ViT-L + ViT+G | 0.12B + 0.69B | SDXL | Apache 2.0 | 2023 October |
| Segmind | [Vega](https://huggingface.co/segmind/Segmind-Vega) | | 6.43GB | UNet | 0.75B | CLiP ViT-L + ViT+G | 0.12B + 0.69B | SDXL | Apache 2.0 | 2023 November |
| Segmind | [Tiny](https://huggingface.co/segmind/tiny-sd) | | 1.03GB | UNet | 0.32B | CLiP ViT-L | 0.12B | SDXL | OpenRAIL | 2023 July |
| Thu-ML | UniDiffuser | [v1](https://huggingface.co/thu-ml/unidiffuser-v1) | 5.37GB | U-ViT | 0.95B | CLiP ViT-L + CLiP ViT-B | 0.12B + 0.16B | VAE | AGPL 3 | 2023 May |
| Kwai | [Kolors](https://huggingface.co/Kwai-Kolors/Kolors) | | 17.40GB | UNnet | 2.58B | ChatGLM | 6.24B | VAE | Apache 2.0 | 2024 July |
| PlaygroundAI | Playground | [1.0](https://huggingface.co/playgroundai/playground-v1) | 4.95GB | UNet | 0.86B | CLiP ViT-L | 0.12B | VAE | ? | 2023 December |
| PlaygroundAI | Playground | [2.x 256/512/1024](https://huggingface.co/playgroundai/playground-v2-256px-base) | 13.35GB | UNet | 2.56B | CLiP ViT-L + ViT+G | 0.12B + 0.69B | VAE | [Proprietary](https://huggingface.co/playgroundai/playground-v2-1024px-aesthetic/blob/main/LICENSE.md) | 2023 December |
| Tencent | HunyuanDiT | [1.2](https://huggingface.co/Tencent-Hunyuan/HunyuanDiT) | 14.09GB | DiT | 1.5B | BERT + T5-XL | 3.52B + 1.67B | SDXL | [Proprietary](https://huggingface.co/Tencent-Hunyuan/HunyuanDiT/blob/main/LICENSE.txt) | 2024 May |
| Tencent | Hunyuan Image | [2.1](https://huggingface.co/tencent/HunyuanImage-2.1) | 34.9GB | MMDiT | 17.4B | Qwen2.5-VL-7B + T5 | 8.29B + 0.22B | Hunyuan Image | [Proprietary](https://github.com/Tencent-Hunyuan/HunyuanImage-2.1/blob/main/LICENSE) | 2025 August |
| Warp AI | [Wuerstchen](https://huggingface.co/warp-ai/wuerstchen) | | 12.16GB | Multi-stage UNet | 1.0B + 1.05B | CLiP ViT-L + ViT+G | 0.12B + 0.69B | 42x VQE | MIT | 2023 August |
| Kandinsky | Kandinsky | [2.1](https://huggingface.co/ai-forever/Kandinsky_2.1) | 5.15GB | Unet | 1.25B | CLiP ViT-G | 0.69B | SBER MOVQGAN | Apache 2.0 | 2023 April |
| Kandinsky | Kandinsky | [2.2](https://github.com/ai-forever/Kandinsky-2) | 5.15GB | Unet | 1.25B | CLiP ViT-G | 0.69B | SBER MOVQGAN | Apache 2.0 | 2023 July |
| Kandinsky | Kandinsky | [3.0](https://huggingface.co/ai-forever/Kandinsky3.0) | 27.72GB | Unet | 3.05B | T5-XXXL | 8.72B | SBER MOVQGAN | Apache 2.0 | 2023 November |
| Kandinsky | Kandinsky | [5.0 T2I Lite](https://huggingface.co/kandinskylab/Kandinsky-5.0-T2I-Lite-sft-Diffusers) | 33.20GB | DiT | 6B | Qwen2.5-VL-7B + CLiP ViT-L | 8.29B + 0.12B | Flux | MIT | 2025 November |
| Kandinsky | Kandinsky | [5.0 I2I Lite](https://huggingface.co/kandinskylab/Kandinsky-5.0-I2I-Lite-sft-Diffusers) | 33.20GB | DiT | 6B | Qwen2.5-VL-7B + CLiP ViT-L | 8.29B + 0.12B | Flux | MIT | 2025 November |
| Z.ai | CogView | [3 Plus](https://huggingface.co/zai-org/CogView3-Plus-3B) | 24.96GB | DiT | 2.85B | T5-XXL | 4.76B | CogView | Apache 2.0 | 2024 October |
| Z.ai | CogView | [4](https://huggingface.co/zai-org/CogView4-6B) | 30.39GB | DiT | 6.37B | GLM-4 | 9.40B | CogView | Apache 2.0 | 2025 March |
| Z.ai | [GLM Image](https://huggingface.co/zai-org/GLM-Image) | | 35.8GB | Autoregressive transformer + DiT | 7B | GLM-4-9B-0414 | 9B | GLM Image | MIT | 2026 January |
| IDKiro | [SDXS](https://huggingface.co/IDKiro/sdxs-512-0.9) | | 2.05GB | UNet | 0.32B | CLiP ViT-L | 0.12B | VAE | OpenRAIL | 2024 March |
| Open-MUSE | aMUSEd | [256](https://huggingface.co/amused/amused-256) | 3.41GB | ViT | 0.60B | CLiP ViT-L | 0.12B | VQ | OpenRAIL | 2023 December |
| Koala | Koala | [700M](https://huggingface.co/etri-vilab/koala-700m) | 6.58GB | UNet | 0.78B | CLiP ViT-L + ViT+G | 0.12B + 0.69B | VAE | [Proprietary](https://github.com/youngwanLEE/sdxl-koala/blob/main/LICENSE.md) | 2024 January |
| Salesforce | [BLIP-Diffusion](https://github.com/salesforce/LAVIS/tree/main/projects/blip-diffusion) | | 7.23GB | UNet | 0.86B | CLiP ViT-L + BLiP-2 | 0.12B + 0.49B | VAE | BSD 3 | 2023 July |
| XCLiu | [InstaFlow](https://huggingface.co/XCLiu/instaflow_0_9B_from_sd_1_5) | 0.9B | 3.97GB | | | | | | | 2023 October |
| DeepFloyd | IF | [M](https://github.com/deep-floyd/IF) | 12.79GB | Multi-stage UNet | 0.37B + 0.46B | T5-XXL | 4.76B | Pixel | [Proprietary](https://github.com/deep-floyd/IF/blob/develop/LICENSE-MODEL) | 2023 April |
| DeepFloyd | IF | [L](https://github.com/deep-floyd/IF) | 15.48GB | Multi-stage UNet | 0.61B + 0.93B | T5-XXL | 4.76B | Pixel | [Proprietary](https://github.com/deep-floyd/IF/blob/develop/LICENSE-MODEL) | 2023 April |
| MeissonFlow | [Meissonic](https://huggingface.co/MeissonFlow/Meissonic) | | 3.64GB | DiT | 1.18B | CLiP ViT-H | 0.35B | VQ | Apache 2.0 | 2024 October |
| VectorSpaceLab | OmniGen | [v1](https://huggingface.co/Shitao/OmniGen-v1) | 15.47GB | Transformer | 3.76B | Phi-3 | 0 | VAE | MIT | 2024 October |
| VectorSpaceLab | OmniGen | [v2](https://huggingface.co/OmniGen2/OmniGen2) | 30.50GB | Transformer | 3.97B | Qwen-VL-2.5 | 3.75B | Flux | Apache 2.0 | 2025 June |
| HiDream-AI | HiDream | [I1 Fast](https://huggingface.co/HiDream-ai/HiDream-I1-Fast)/[Dev](https://huggingface.co/HiDream-ai/HiDream-I1-Dev)/[Full](https://huggingface.co/HiDream-ai/HiDream-I1-Full) | 42.71 GB + 15.69 | Sparse MMDiT | 17.10B | CLiP ViT-L + ViT+G + T5-XXL + LLama-3.1-8B | 0.12B + 0.69B + 2.95B + 4.54B | Flux | MIT | 2025 April |
| HiDream-AI | HiDream | [O1-Image](https://huggingface.co/HiDream-ai/HiDream-O1-Image) | 35.2 GB | UiT | 8.8B | None | - | None | MIT | 2026 May |
| Alibaba/Wan-AI | WAN | [2.1 1.3B](https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B) | 27.72GB | DiT | 1.42xB | UMT5-XXL | 5.68B | Wan | Apache 2.0 | 2025 February |
| Alibaba/Wan-AI | WAN | [2.1 14B](https://huggingface.co/Wan-AI/Wan2.1-T2V-14B) | 78.52GB | DiT | B | UMT5-XXL | 14.28B | Wan | Apache 2.0 | 2025 February |
| Bria | Bria | [3.2](https://huggingface.co/briaai/BRIA-3.2) | 18.66GB | MMDiT | 3.78B | T5-XXL | 4.76B | 16ch VAE | Proprietary | 2025 June |
| Alibaba/Qwen | [Qwen-Image](https://huggingface.co/Qwen/Qwen-Image) | | 56.10GB | MMDiT | 20.43B | Qwen2.5-VL-7B | 8.29B | Qwen Image | Apache 2.0 | 2025 August |
| Alibaba/Qwen | Qwen-Image | [2512](https://huggingface.co/Qwen/Qwen-Image-2512) | 56.10GB | MMDiT | 20.43B | Qwen2.5-VL-7B | 8.29B | Qwen Image | Apache 2.0 | 2025 December |
| Alibaba/Qwen | [Qwen-Image-Edit](https://huggingface.co/Qwen/Qwen-Image-Edit) | | 56.10GB | MMDiT | 20.43B | Qwen2.5-VL-7B | 8.29B | Qwen Image | Apache 2.0 | 2025 August |
| Alibaba/Qwen | Qwen-Image-Edit | [2509](https://huggingface.co/Qwen/Qwen-Image-Edit-2509) | 56.10GB | MMDiT | 20.43B | Qwen2.5-VL-7B | 8.29B | Qwen Image | Apache 2.0 | 2025 September |
| Alibaba/Qwen | Qwen-Image-Edit | [2511](https://huggingface.co/Qwen/Qwen-Image-Edit-2511) | 56.10GB | MMDiT | 20.43B | Qwen2.5-VL-7B | 8.29B | Qwen Image | Apache 2.0 | 2025 December |
| Alibaba/Qwen | [Qwen-Image-Layered](https://huggingface.co/Qwen/Qwen-Image-Layered) | | 56.10GB | MMDiT | 20.43B | Qwen2.5-VL-7B | 8.29B | Qwen Image Layered | Apache 2.0 | 2025 December |
| Photoroom | PRX | [1024 T2I beta](https://huggingface.co/Photoroom/prx-1024-t2i-beta) | 15.5GB | MMDiT | 1.3B | T5-Gemma-2B-2B-UL2 | 2B | Flux | Apache 2.0 | 2025 November |
| Alibaba/Tongyi-MAI | Z-Image | [Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) | 32.9GB | S3-DiT | 6.1B | Qwen3-4B | 4B | Flux | Apache 2.0 | 2025 November |
| Alibaba/Tongyi-MAI | [Z-Image](https://huggingface.co/Tongyi-MAI/Z-Image) | | 20.5GB | S3-DiT | 6.1B | Qwen3-4B | 4B | Flux | Apache 2.0 | 2026 January |
| Meituan | [Longcat Image](https://huggingface.co/meituan-longcat/LongCat-Image) | | 29.3GB | MMDiT | 6B | Qwen2.5-VL-7B | 8.29B | Flux | Apache 2.0 | 2025 December |
| Meituan | Longcat Image | [Edit](https://huggingface.co/meituan-longcat/LongCat-Image-Edit) | 29.3GB | MMDiT | 6B | Qwen2.5-VL-7B | 8.29B | Flux | Apache 2.0 | 2025 December |
| AIDC-AI | [Ovis Image 7B](https://huggingface.co/AIDC-AI/Ovis-Image-7B) | | 23.38GB | MMDiT | 7B | Ovis2.5 2B | 2.5B | Flux | Apache 2.0 | 2025 November |
| Circlestone Labs | [Anima](https://huggingface.co/circlestone-labs/Anima) | | 14GB | DiT | 2B | Qwen3-0.6B | 0.6B | Qwen Image | [Proprietary](https://huggingface.co/circlestone-labs/Anima/blob/main/LICENSE.md) | 2026 January |
| Baidu | [ERNIE-Image](https://huggingface.co/baidu/ERNIE-Image) | | 31.6GB | DiT | 6B | Ministral 3 3B | 3B | Flux 2 | Apache 2.0 | 2026 April |
| Nucleus AI | [Nucleus Image](https://huggingface.co/NucleusAI/Nucleus-Image) | | 51.7GB | Sparse MMDiT | 17B | Qwen3-VL-8B | 8B | Qwen Image | Apache 2.0 | 2026 March |
| JoyAI | [JoyAI Image Edit](https://huggingface.co/jdopensource/JoyAI-Image-Edit-Diffusers) | | 50.4GB | MMDiT | 16B | Qwen3-VL-8B (modified) | 8B | Wan | Apache 2.0 | 2026 March |
| StepFun | Step-1X-Edit | [v1p1](https://huggingface.co/stepfun-ai/Step1X-Edit-v1p1-diffusers) | 41.8GB | MMDiT | 11.9B | Qwen2.5-VL-7B | 8.29B | Flux | Apache 2.0 | 2025 September |
| iitolstykh | [VIBE-Edit](https://huggingface.co/iitolstykh/VIBE-Image-Edit) | | 9.34GB | DiT | 1.60B | Qwen3-VL-2B | 2B | DC-AE | [Proprietary](https://huggingface.co/Efficient-Large-Model/SANA1.5_4.8B_1024px_diffusers/blob/main/LICENSE.txt) | 2025 December |
| Microsoft | [Lens](https://huggingface.co/microsoft/Lens) | | 30.7GB | MMDiT | 3.8B | GPT-OSS 20B | 20B | Flux 2 | MIT | 2026 May |

## Additional Base Reference Models

Rows below cover base-catalog entries and variants not represented explicitly above. Blank technical fields are not verified.

| Publisher | Model | Version | Size | Diffusion Architecture | Model Params | Text Encoder(s) | TE Params | Auto Encoder | License | Release date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| StabilityAI | Stable Diffusion | [2.1 V](https://github.com/Stability-AI/stablediffusion/) | 2.58GB | | | | | | | 2022 December |
| PixArt | Alpha | [XL 2 Medium](https://huggingface.co/PixArt-alpha/PixArt-XL-2-512x512) | 29.36GB | | | | | | | 2023 November |
| Segmind | SegMoE | [SD 4x2](https://huggingface.co/segmind/SegMoE-SD-4x2-v0) | 3.04GB | | | | | | | 2024 January |
| Segmind | SegMoE | [XL 4x2](https://huggingface.co/segmind/SegMoE-4x2-v0) | 15.77GB | | | | | | | 2024 January |
| PlaygroundAI | Playground | [v2.5](https://huggingface.co/playgroundai/playground-v2.5-1024px-aesthetic) | 38.77GB | | | | | | | 2024 February |
| PixArt | Sigma | [XL 2 Small 512](https://huggingface.co/PixArt-alpha/PixArt-Sigma-XL-2-512-MS) | 2.28GB | | | | | | | 2024 April |
| PixArt | Sigma | [XL 2 Large 2K](https://huggingface.co/PixArt-alpha/PixArt-Sigma-XL-2-2K-MS) | 2.28GB | | | | | | | 2024 April |
| NVLabs | Sana | [1.0 1.6B 2K](https://huggingface.co/Efficient-Large-Model/Sana_1600M_2Kpx_BF16_diffusers) | 21.03GB | | | | | | | 2024 December |
| NVLabs | Sana | [1.0 0.6B 512](https://huggingface.co/Efficient-Large-Model/Sana_600M_512px_diffusers) | 15.37GB | | | | | | | 2024 December |
| NVLabs | Sana | [1.0 1.6B 4K](https://huggingface.co/Efficient-Large-Model/Sana_1600M_4Kpx_BF16_diffusers) | 21.03GB | | | | | | | 2025 January |
| Tencent | HunyuanDiT | [1.1](https://huggingface.co/Tencent-Hunyuan/HunyuanDiT-v1.1-Diffusers) | 13.49GB | | | | | | | 2024 June |
| HiDream-AI | HiDream-E1 | [Full](https://huggingface.co/HiDream-ai/HiDream-E1-Full) | 43.94GB | | | | | | | 2025 April |
| Wan-AI | WAN | [2.2 5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B-Diffusers) | 31.83GB | | | | | | | 2025 July |
| Wan-AI | WAN | [2.2 A14B T2I](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B-Diffusers) | 117.51GB | | | | | | | 2025 July |
| Wan-AI | WAN | [2.2 A14B I2I](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B-Diffusers) | 117.52GB | | | | | | | 2025 July |
| HiDream-AI | HiDream-E1 | [1.1](https://huggingface.co/HiDream-ai/HiDream-E1-1) | 43.94GB | | | | | | | 2025 July |
| lodestones | Chroma | v50 Preview Annealed | 25.6GB | | | | | | | 2025 August |
| X-Omni | X-Omni | [SFT](https://huggingface.co/X-Omni/X-Omni-SFT) | 23.8GB | | | | | | | 2025 August |
| KBlueLeaf | HDM-XUT | [340M Anime](https://huggingface.co/KBlueLeaf/HDM-xut-340M-anime) | 2.2GB | | | | | | | 2025 August |
| Wan-AI | WAN | 2.2 14B VACE | 75.64GB | | | | | | | 2025 September |
| Tencent | Hunyuan Image | [2.1 Refiner](https://huggingface.co/hunyuanvideo-community/HunyuanImage-2.1-Refiner-Diffusers) | 45.78GB | | | | | | | 2025 September |
| nVidia | ChronoEdit | [14B](https://huggingface.co/nvidia/ChronoEdit-14B-Diffusers) | 82.71GB | | | | | | | 2025 October |
| Bria | FIBO | [1.0](https://huggingface.co/briaai/FIBO) | 23.79GB | | | | | | | 2025 October |
| Bria | FIBO-Edit | [1.0](https://huggingface.co/briaai/Fibo-Edit) | 22.47GB | | | | | | | 2026 January |
| Owen777 | UltraFlux | [v1](https://huggingface.co/Owen777/UltraFlux-v1) | 31.58GB | | | | | | | 2025 November |
| IDKiro | SDXS | [DreamShaper 512](https://huggingface.co/IDKiro/sdxs-512-dreamshaper) | 1.64GB | | | | | | | 2024 April |
| Bria | FIBO | [1.5](https://huggingface.co/briaai/Fibo-1.5) | 23.79GB | | | | | | | 2026 September |
| Bria | FIBO 2.0 | [Dev](https://huggingface.co/briaai/Fibo-2.0-dev) | 23.75GB | Single-stream flow-matching DiT | 8.1B | Qwen3-VL-4B | 4B | FLUX.2 | CC BY-NC 4.0 | 2026 October |
| Bria | FIBO-Edit | [1.5](https://huggingface.co/briaai/Fibo-Edit-1.5-base) | 22.47GB | | | | | | | 2026 September |
| Alibaba/Qwen | Qwen-Image | [2.1](https://huggingface.co/Qwen/Qwen-Image-2.1) | 30.86GB | | | | | | | 2026 September |
| Microsoft | Lens | [Base](https://huggingface.co/microsoft/Lens) | 28.43GB | | | | | | | 2026 May |
| vladmandic | Anima | [1.0 Base](https://huggingface.co/circlestone-labs/Anima) | 4.99GB | | | | | | | 2026 May |
| Boogu | Boogu Image | [0.1 Base](https://huggingface.co/Boogu/Boogu-Image-0.1-Base) | 35.81GB | | | | | | | 2026 June |
| Boogu | Boogu Image | [0.1 Edit](https://huggingface.co/Boogu/Boogu-Image-0.1-Edit) | 35.81GB | | | | | | | 2026 June |
| CalamitousFelicitousness | Ideogram | [4](https://huggingface.co/CalamitousFelicitousness/Ideogram-4-bf16-Diffusers) | 49.9GB | | | | | | | 2026 June |
| Ideogram | Ideogram | [4.6 dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | 37.97GB | Flow-matching single-stream DiT | 9.3B | Qwen3-VL-8B-Instruct | 8B | Flux 2 | [Ideogram 4.6 Non-Commercial](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev/blob/main/model_licenses/LICENSE-IDEOGRAM-4-6-NON-COMMERCIAL) | 2026 December |
| CalamitousFelicitousness | Krea | [2 Base](https://huggingface.co/CalamitousFelicitousness/Krea-2-Base-Diffusers) | 33.5GB | | | | | | | 2026 June |
| Photoroom | PRXPixel | | 16.25GB | | | | | | | 2026 June |
| CalamitousFelicitousness | Anima | 1.0 Aesthetic | 4.99GB | | | | | | | 2026 July |
| SD-Next | Anima | [1.1 Aesthetic](https://huggingface.co/SD-Next/Anima-1.1-Aesthetic) | 5.25GB | | | | | | | 2026 July |
| JoyAI | Image Edit | [Plus](https://huggingface.co/jdopensource/JoyAI-Image-Edit-Plus-Diffusers) | 47.98GB | | | | | | | 2026 July |
| vladmandic | Mage-Flow | 4B | 16.19GB | | | | | | | 2026 July |
| SeFi-Image | SeFi-Image | [1B Base](https://huggingface.co/SeFi-Image/SeFi-Image-1B-Base-diffusers) | 6.32GB | | | | | | | 2026 July |
| SeFi-Image | SeFi-Image | [2B Base](https://huggingface.co/SeFi-Image/SeFi-Image-2B-Base-diffusers) | 8.18GB | | | | | | | 2026 July |
| SeFi-Image | SeFi-Image | [5B Base](https://huggingface.co/SeFi-Image/SeFi-Image-5B-Base-diffusers) | 17.69GB | | | | | | | 2026 July |
| SeFi-Image | SeFi-Image | [5B RL](https://huggingface.co/SeFi-Image/SeFi-Image-5B-RL-diffusers) | 17.69GB | | | | | | | 2026 July |
| CalamitousFelicitousness | Anima | 2.9B Preview v1 | 7.32GB | | | | | | | 2026 August |
| MiniMaxAI | MiniMax-H3 | [Base](https://huggingface.co/MiniMaxAI/MiniMax-H3) | 134.12GB | | | | | | | 2026 August |
| MiniMaxAI | MiniMax-H3 | [Ref2VA](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/main/ref2va) | 134.12GB | | | | | | | 2026 August |
| MiniMaxAI | MiniMax-H3 | [Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image) | 135.35GB | | | | | | | 2026 November |
| inclusionAI | LLaDA-Image | | 37.15GB | | | | | | | 2026 September |
| inclusionAI | Ming-Image | 0.1 Design | 41.4GB | | | | | | | 2026 October |
| inclusionAI | Ming-Image | [0.2 Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) | 49.83GB | Flow-matching DiT | 6B | Ming-Image | | RGBA VAE | MIT | 2026 November |
| Black Forest Labs | FLUX | 3 Klein Base | 20.34GB | | | | | | | 2026 October |
| OpenMOSS | MOSS-Image | SFT | 27.22GB | | | | | | | 2026 October |
| OpenMOSS | MOSS-Image | Base | 27.22GB | | | | | | | 2026 October |
| jixin0101 | ObjectClear | | 7.795GB | | | | | | | 2025 July |
| AiArtLab | SDXS | [1B](https://huggingface.co/AiArtLab/sdxs-1b) | 10.46GB | | | | | | | 2026 January |

## Notes

- Created using the [SD.Next](https://github.com/vladmandic/sdnext/) built-in model analyzer.
- Parameter count is proportional to model complexity and capacity, but image quality also depends on training data and training duration.
- Size refers to the original model variant in 16-bit precision where available. Quantized variants may be smaller.
- Distilled variants are not included, because distillation typically does not change the underlying model parameter count (for example Turbo, LCM, Hyper, Lightning, Dev, Schnell).
