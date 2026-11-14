The original FP32 FontCLIP ViT-B/32 image encoder producing 512-dimensional font embeddings.

The model ID and release tag are `fontclip-vit-b32-v1`.

The release includes the approximately 352 MB ONNX model, attribute directions
regenerated against this FP32 artifact for all 37 attributes, the model API v1
manifest. Attribution and licensing information is documented in the
[repository README](https://github.com/MugiSus/fontcluster-models#attribution-and-licensing).

## Licensing

The FontCLIP `model.onnx` asset is distributed under the MIT License, following
[the upstream maintainer's confirmation for the pretrained weights](https://github.com/yukistavailable/FontCLIP/issues/13#issuecomment-5747272371).
Redistributors must include the copyright notices and full
[MIT license text](https://github.com/MugiSus/fontcluster-models/blob/main/LICENSES/FontCLIP-MIT.txt)
with the model.

The separately fitted `attribute_directions.json` is not covered by this MIT
designation. Its source dataset is CC BY-NC, and the terms for the resulting
vectors require separate clarification. See the
[attribute-direction licensing notes](https://github.com/MugiSus/fontcluster-models#attribute-directions).
