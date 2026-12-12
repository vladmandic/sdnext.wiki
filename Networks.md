# Networks

The Networks button under Generation Controls opens a convenient side menu, providing shortcuts to your:

- Models
- LoRAs: see [LoRA](LoRA) for more information
- Styles: see [Styles](Styles) for more information
- Embeddings
- VAEs
- Latent history

## Reference models

In the Models tab, you can find the Reference models section.
This section contains predefined models that can be selected and used immediately.
After you select a reference model, it is automatically downloaded and saved for future use.

> [!TIP]
> Reference models are the recommended way to start with any base model.

You can hide the Reference models section in *Settings -> Networks*.

## Latent history  

Near the end of each generation workflow, its latents (raw model data before final decoding) are added to latent history.
This lets you reuse and reprocess intermediate states.

For example, *text + refine + detailer* will generate 3 entries in latent history, one for each step.  
You can then **reprocess** any of these steps with different settings or even different models.

You can control latent history length in *Settings -> Execution*.
