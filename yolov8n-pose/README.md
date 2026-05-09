# yolov8n-pose

Input size: `640x640`  
Cut ONNX output: `yolov8n-pose_9head.onnx`

```bash
cd yolov8n-pose
conda activate yolo-export
yolo export model=yolov8n-pose format=onnx opset=13 imgsz=640

conda activate np8-cp310
python cut_onnx.py
cd ..
python prepare_calibration_data.py path=./datasets/coco128/images/train2017 imgsz=640
cd yolov8n-pose
python convert_mtk_fp32.py
python convert_mtk_int8.py
```
