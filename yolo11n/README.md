# yolo11n

Input size: `1024x1024`  
Cut ONNX output: `yolo11n_6head.onnx`

```bash
cd yolo11n
conda activate yolo-export
yolo export model=yolo11n format=onnx opset=13 imgsz=1024

conda activate np8-cp310
python cut_onnx.py
cd ..
python prepare_calibration_data.py path=./datasets/coco128/images/train2017 imgsz=1024
cd yolo11n
python convert_mtk_fp32.py
python convert_mtk_int8.py
```

Outputs:
- `yolo11n_mtk_fp32.tflite`
- `yolo11n_mtk_int8.tflite`
