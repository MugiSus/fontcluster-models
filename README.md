# FontCluster models

This repository is the release source for optional embedding models used by
[FontCluster](https://github.com/MugiSus/fontcluster).

## Distribution contract

Each model is published as one GitHub Release whose tag exactly matches the ID
stored in `model.json`. That ID is also the directory name used by FontCluster
under Application Support. Every release contains these three assets:

- `model.json`
- `model.onnx`
- `attribute_directions.json`

Bundles with custom prompt support also include `text_model.onnx` and
`tokenizer.json`. Both text assets are required together. The precision in the
bundle name refers to the image encoder. All three v2 bundles use the same
FP16-weight text encoder.

FontCluster accepts model API version 1 with this image inference contract:

| Field | Value |
| --- | --- |
| Input | `gray_image`, float32, `[8, 1, 224, 224]` |
| Output | `embedding`, float32, `[8, 512]` |
| Preprocessing | `fontcluster_grayscale_mask_v1` |
| Output normalization | L2-normalized |

Release assets are installed together as one bundle. Attribute directions are
specific to the image encoder. Fit them again whenever its weights change.

`model.json` is FontCluster's bundle manifest, not an external model format.
It contains the model API version, identity and display metadata, an optional
parameter count, and the checksums used to validate an installed bundle. A
separate schema version is intentionally omitted: additive metadata remains
backward-compatible, while an incompatible inference contract requires a new
model API version.

`parameterCount` is the total number of scalar elements in the source inference
module's parameter tensors immediately before ONNX export. Non-parameter
buffers, preprocessing constants, and export-generated initializers are
excluded. It may be omitted when that source-level count cannot be established
reliably.

## Model versions

A model ID identifies one exact selectable bundle. A retrained model, a
converted model whose bytes or output changes, regenerated attribute
directions, or any other bundle change must use a new model ID.

This repository uses regular mutable GitHub Releases. FontCluster accepts
published releases and ignores drafts and prereleases; it does not require the
GitHub `immutable` flag. Validate every asset before publishing. Do not
silently replace assets after a model is available to FontCluster users;
withdraw the release and publish the changed bundle under a new model ID.

## Repository layout

`models/<model-id>/` contains the tracked manifest for each model.
`releases/<model-id>.md` contains the corresponding release-note source. Large
generated assets are not committed. Assemble the release assets in a
separate staging directory after validating the model. GitHub records a SHA-256
digest for each uploaded release asset; FontCluster verifies those digests
while downloading.

## Available model sources

| Model ID | Display name | Notes |
| --- | --- | --- |
| `mobilenet-v4-medium-v1` | MobileNet V4 Medium | Default compact 512-dimensional model, downloaded on demand. |
| `fontclip-vit-b32-v1` | FontCLIP ViT-B/32 | 512-dimensional FontCLIP ONNX model with FP32 parameters. |
| `fontclip-vit-b32-fp32-v2` | FontCLIP ViT-B/32 FP32 | Image encoder with custom text prompts. |
| `fontclip-vit-b32-fp16-v2` | FontCLIP ViT-B/32 FP16 | Image encoder with custom text prompts. |
| `fontclip-vit-b32-int8-v2` | FontCLIP ViT-B/32 INT8 | Image encoder with custom text prompts. |

## Attribution and licensing

### FontCLIP model

The `fontclip-vit-b32-v1/model.onnx` release asset is an FP32 image-encoder
conversion of the official pretrained
[FontCLIP](https://github.com/yukistavailable/FontCLIP) checkpoint, built on
[OpenAI CLIP](https://github.com/openai/CLIP).

FontCLIP's maintainer explicitly confirms that the pretrained weights are
MIT-licensed in
[issue #13](https://github.com/yukistavailable/FontCLIP/issues/13#issuecomment-5747272371).
The FontCLIP ONNX model is therefore distributed under the MIT License.
The upstream copyright notices and full license text are preserved in
[LICENSES/FontCLIP-MIT.txt](LICENSES/FontCLIP-MIT.txt).

MIT permits use, modification, redistribution, and sale, provided that the
copyright and permission notices are retained. When redistributing the model,
including converted or quantized versions and browser-delivered copies, include
the full license file with the distribution. A paper citation alone does not
replace these notices.

This MIT designation applies to the FontCLIP model, not to every file in the
bundle or every component of the upstream repository. In particular, upstream
VPT and vector-optimization code have separate noncommercial terms; see
[FontCLIP's license documentation](https://github.com/yukistavailable/FontCLIP#licenses).

### Attribute directions

The model-specific `attribute_directions.json` files were fitted using the font
images and attribute ratings published with:

> Peter O'Donovan, Jānis Lībeks, Aseem Agarwala, and Aaron Hertzmann.
> *Exploratory Font Selection Using Crowdsourced Attributes.*
> ACM Transactions on Graphics 33(4), 2014 (Proc. SIGGRAPH).

The [official dataset](https://www.dgp.toronto.edu/~donovan/font/), specifically
`attributeData/readme.txt` in
[`attribute.zip`](https://www.dgp.toronto.edu/~donovan/font/attribute.zip),
states Creative Commons Attribution-NonCommercial (CC BY-NC), without specifying
a license version, and requests citation of the paper.

FontCLIP's MIT license does not establish a license for these separately fitted
attribute directions. Whether the dataset's terms apply to the resulting
vectors has not been established here. Commercial redistribution of the complete
bundle therefore requires separate clarification for the attribute directions;
the MIT status of the model alone does not resolve that question.

### MobileNet V4 models

MobileNet V4 support used for the compact model is available through
[timm](https://github.com/huggingface/pytorch-image-models). Its source-code
license does not by itself establish a license for the distilled model weights.
No weights license is asserted here for the MobileNet V4 models; their training
provenance and redistribution terms require separate review.

This section records provenance and licensing by artifact. It does not assign
one license to all model releases.
