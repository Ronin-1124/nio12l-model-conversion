# yolo11n-obb

Input size: `1024x1024`  
Cut ONNX output: `yolo11n-obb_9head.onnx`

```bash
cd yolo11n-obb
conda activate yolo-export
yolo export model=yolo11n-obb format=onnx opset=13 imgsz=1024

conda activate np8-cp310
python cut_onnx.py
cd ..
python prepare_calibration_data.py path=./datasets/dota128/images/train imgsz=1024
cd yolo11n-obb
python convert_mtk_fp32.py
python convert_mtk_int8.py
```
