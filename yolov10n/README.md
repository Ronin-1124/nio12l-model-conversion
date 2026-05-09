# yolov10n

Input size: `512x512`  
Cut ONNX output: `yolov10n_6head.onnx`

```bash
cd yolov10n
conda activate yolo-export
yolo export model=yolov10n format=onnx opset=13 imgsz=512

conda activate np8-cp310
python cut_onnx.py
python check_yolo_model_list.py
cd ..
python prepare_calibration_data.py path=./datasets/coco128/images/train2017 imgsz=512
cd yolov10n
python convert_mtk_fp32.py
python convert_mtk_int8.py
```

Outputs:
- `yolov10n_mtk_fp32.tflite`
- `yolov10n_mtk_int8.tflite`
