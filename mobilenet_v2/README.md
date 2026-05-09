# mobilenet_v2

This example uses TensorFlow SavedModel downloaded by `download_model.py`.

```bash
cd mobilenet_v2
conda activate np8-cp310
python download_model.py

cd ..
python prepare_calibration_data.py path=./datasets/imagenet100 imgsz=224

cd mobilenet_v2
python convert_mtk_fp32.py
python convert_mtk_int8.py
```

Note: calibration files are generated in NCHW and transposed to NHWC in the script.
