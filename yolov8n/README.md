# yolov8n

Input size: `640x640`  
Cut ONNX output: `yolov8n_3head.onnx`

```bash
cd yolov8n
conda activate yolo-export
yolo export model=yolov8n format=onnx opset=13 imgsz=640

conda activate np8-cp310
python cut_onnx.py
cd ..
python prepare_calibration_data.py path=./datasets/coco128/images/train2017 imgsz=640
cd yolov8n
python convert_mtk_fp32.py
python convert_mtk_int8.py
```

Outputs:
- `yolov8n_mtk_fp32.tflite`
- `yolov8n_mtk_int8.tflite`
