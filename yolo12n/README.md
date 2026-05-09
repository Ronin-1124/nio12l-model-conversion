# yolo12n

Input size: `512x512`  
Cut ONNX output: `yolo12n_6head.onnx`

```bash
cd yolo12n
conda activate yolo-export
yolo export model=yolo12n format=onnx opset=13 imgsz=512

conda activate np8-cp310
python cut_onnx.py
cd ..
python prepare_calibration_data.py path=./datasets/coco128/images/train2017 imgsz=512
cd yolo12n
python convert_mtk_fp32.py
python convert_mtk_int8.py
```

Outputs:
- `yolo12n_mtk_fp32.tflite`
- `yolo12n_mtk_int8.tflite`
