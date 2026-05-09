# yolov8n-obb

Input size: `1024x1024`  
Cut ONNX output: `yolov8n-obb_9head.onnx`

```bash
cd yolov8n-obb
conda activate yolo-export
yolo export model=yolov8n-obb format=onnx opset=13 imgsz=1024

conda activate np8-cp310
python cut_onnx.py
cd ..
python prepare_calibration_data.py path=./datasets/dota128/images/train imgsz=1024
cd yolov8n-obb
python convert_mtk_fp32.py
python convert_mtk_int8.py
```
