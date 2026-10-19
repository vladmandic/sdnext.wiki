# SD.Next Docker Image for CUDA 

**SD.Next** is an open-source web interface for generating and editing images and video with diffusion models  

This image is built for NVIDIA GPUs and includes CUDA-enabled PyTorch and the dependencies needed to run SD.Next  

## Run

> [!IMPORTANT]
> Requires Docker with the NVIDIA Container Toolkit configured.

> [!TIP]
> Image is intended to run statelessly  
> Expose `data` and `models` folder to the container for persistent storage  

```bash
docker run --name sdnext --rm --gpus all \
	-p 7860:7860 \
	-v sdnext-data:/mnt/data \
	-v sdnext-models:/mnt/models \
	vladmandic/sdnext-cuda:latest
```

Open [http://localhost:7860](http://localhost:7860)  

See [Documentation](https://vladmandic.github.io/sdnext-docs/), [Docker guide](https://github.com/vladmandic/sdnext/wiki/Docker), [Supported models](https://vladmandic.github.io/sdnext-docs/Model-Support/), and the [Source Repository](https://github.com/vladmandic/sdnext)
