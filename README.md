# camvault-models

Model files that [camvault](https://github.com/yildizoglu/camvault) downloads on
demand. Each file is attached to a release; camvault checks its SHA-256 before
using it.

| File | Release | Size | SHA-256 |
|---|---|---|---|
| `rfdetr-large.onnx` | `rfdetr-large-2026` | 130 693 151 bytes | `711dcb9e4fe055260fb0e2662882d218f04a751cd2cdab471fa0210e1d3d9a4f` |

## rfdetr-large.onnx

An ONNX export of the RF-DETR Large detector (2026 weights) by Roboflow,
made with the `rfdetr` Python package 1.13.1 (`RFDETRLarge().export()`), opset 17.
The weights are not changed.

- Input `input`: float32 `[1, 3, 704, 704]`, RGB scaled to 0..1, then
  normalised with ImageNet mean `[0.485, 0.456, 0.406]` and std
  `[0.229, 0.224, 0.225]`.
- Output `dets`: `[1, 300, 4]` boxes as centre x, centre y, width, height,
  normalised to 0..1.
- Output `labels`: `[1, 300, 91]` class logits (apply a sigmoid); COCO class
  index 1 is *person*.

See [NOTICE.md](NOTICE.md) for the licence.
