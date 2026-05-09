# ssd_mobilenet_v2

This example expects `ssd_mobilenet_v2.onnx`, then exports a core ONNX for MTK conversion.

```bash
cd ssd_mobilenet_v2
conda activate np8-cp310
python download_model.py
# Prepare ssd_mobilenet_v2.onnx in this directory if it is not already present.
python export_onnx.py

cd ..
python prepare_calibration_data.py path=./datasets/coco128/images/train2017 imgsz=300

cd ssd_mobilenet_v2
python convert_mtk_fp32.py
python convert_mtk_int8.py
```

Notes:
- `export_onnx.py` generates `ssd_mobilenet_v2_core.onnx`.
- INT8 calibration must match `300x300` input.
