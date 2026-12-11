# camvault-models

Model files that [camvault](https://github.com/yildizoglu/camvault) downloads on
demand. They are attached to the
[`models-1` release](https://github.com/yildizoglu/camvault-models/releases/tag/models-1);
camvault checks each file's SHA-256 before using it.

| File | Size | SHA-256 |
|---|---|---|
| `yolox_l.onnx` | 216 746 733 bytes | `7860ae79de6c89a3c1eb72ae9a2756c0ccfbe04b7791bb5880afabd97855a411` |
| `rfdetr-large.onnx` | 130 693 151 bytes | `711dcb9e4fe055260fb0e2662882d218f04a751cd2cdab471fa0210e1d3d9a4f` |

## yolox_l.onnx

YOLOX-l by Megvii, the `yolox_l.onnx` file of the
[YOLOX 0.1.1rc0 release](https://github.com/Megvii-BaseDetection/YOLOX/releases/tag/0.1.1rc0),
unchanged.

- Input: float32 `[1, 3, 640, 640]`, BGR, raw 0..255, letterboxed to the
  top-left with grey (114) padding.
- Output: `[1, 8400, 85]`: box offsets, objectness and 80 COCO class scores
  on the 8/16/32 stride grids.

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

See [NOTICE.md](NOTICE.md) for the licences.
