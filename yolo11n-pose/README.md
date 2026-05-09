# yolo11n-pose

Input size: `512x512`  
Cut ONNX output: `yolo11n-pose_9head.onnx`

```bash
cd yolo11n-pose
conda activate yolo-export
yolo export model=yolo11n-pose format=onnx opset=13 imgsz=512

conda activate np8-cp310
python cut_onnx.py
cd ..
python prepare_calibration_data.py path=./datasets/coco128/images/train2017 imgsz=512
cd yolo11n-pose
python convert_mtk_fp32.py
python convert_mtk_int8.py
```
