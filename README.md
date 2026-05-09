# MTK Genio 1200 Model Zoo Conversion

This repository contains host-side model conversion examples for MTK Genio 1200 NPU deployment.
Each example exports MTK-compatible TFLite models:

- FP32: `*_mtk_fp32.tflite`
- INT8: `*_mtk_int8.tflite`

The converted models are intended to be copied to a board-side project for runtime validation and integration.

## Environments

Two Conda environments are used:

- `np8-cp310`: main conversion environment (MTK converter, TensorFlow/ONNX tooling)
- `yolo-export`: YOLO ONNX export environment (latest `ultralytics`)

Use `yolo-export` only for exporting YOLO ONNX models. Use `np8-cp310` for all MTK conversion scripts in this repo.

## Repository Layout

- `prepare_calibration_data.py`: generates `calibration_dataset/<imgsz>/batch-*.npy`
- model example directories (such as `yolov8n/`, `mobilenet_v2/`, `ssd_mobilenet_v2/`): conversion pipelines
- `datasets/`: sample image sets for calibration

## Common Workflow

### 1) Prepare source model

- YOLO examples: export ONNX in `yolo-export`
- Non-YOLO examples: use provided `download_model.py` (TF SavedModel) or provide required ONNX manually

Example YOLO export:

```bash
conda activate yolo-export
yolo export model=yolov8n format=onnx opset=13 imgsz=640
```

### 2) Generate calibration dataset (for INT8)

Run at repository root:

```bash
conda activate np8-cp310
python prepare_calibration_data.py path=./datasets/coco128/images/train2017 imgsz=640
```

Set `imgsz` to match the model input size expected by each example (`224`, `300`, `512`, `640`, or `1024`).
INT8 scripts read calibration data from the matching size folder automatically.

### 3) Convert in each example directory

Typical commands:

```bash
python cut_onnx.py          # YOLO examples only
python convert_mtk_fp32.py
python convert_mtk_int8.py
```

Some examples have extra preprocessing scripts (for example `ssd_mobilenet_v2/export_onnx.py`).

## YOLO vs Non-YOLO Notes

- YOLO examples generally start from exported ONNX and use `cut_onnx.py` to keep required outputs.
- MobileNet TF examples load SavedModel and convert through `TensorFlowConverter`.
- ResNet50 / EfficientNet-B0 / SSD examples use ONNX conversion scripts and may require specific input tensor formats.

## Delivering Models to Board

After conversion, copy generated `.tflite` files to the board-side project directory.
`scp` is commonly used in this workflow.

