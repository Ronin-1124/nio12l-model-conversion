# efficientnet_b0_classification

This example converts an ONNX model named `efficient_b0.onnx`.

```bash
cd efficientnet_b0_classification
conda activate np8-cp310
python download_model.py
# Prepare efficient_b0.onnx in this directory if it is not already present.

cd ..
python prepare_calibration_data.py path=./datasets/imagenet100 imgsz=224

cd efficientnet_b0_classification
python convert_mtk_fp32.py
python convert_mtk_int8.py
```

Note: INT8 calibration data is transposed from NCHW to NHWC in `convert_mtk_int8.py`.
