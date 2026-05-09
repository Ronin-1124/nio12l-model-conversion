# yolo11n-seg

Input size: `512x512`  
Cut ONNX output: `yolo11n-seg_10head.onnx`

```bash
cd yolo11n-seg
conda activate yolo-export
yolo export model=yolo11n-seg format=onnx opset=13 imgsz=512

conda activate np8-cp310
python cut_onnx.py
cd ..
python prepare_calibration_data.py path=./datasets/coco128/images/train2017 imgsz=512
cd yolo11n-seg
python convert_mtk_fp32.py
python convert_mtk_int8.py
```
