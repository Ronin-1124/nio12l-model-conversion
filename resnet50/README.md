# resnet50

This example converts an ONNX model named `resnet50.onnx`.

```bash
cd resnet50
conda activate np8-cp310
python download_model.py
# Prepare resnet50.onnx in this directory if it is not already present.

cd ..
python prepare_calibration_data.py path=./datasets/imagenet100 imgsz=224

cd resnet50
python convert_mtk_fp32.py
python convert_mtk_int8.py
```

Note: INT8 calibration data is transposed from NCHW to NHWC in `convert_mtk_int8.py`.
