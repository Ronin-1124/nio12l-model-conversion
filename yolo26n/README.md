# yolo26n

Input size: `512x512`  
Cut ONNX output: `yolo26n_6head.onnx`

```bash
cd yolo26n
conda activate yolo-export
yolo export model=yolo26n format=onnx opset=13 imgsz=512

conda activate np8-cp310
python cut_onnx.py
cd ..
python prepare_calibration_data.py path=./datasets/coco128/images/train2017 imgsz=512
cd yolo26n
python convert_mtk_fp32.py
python convert_mtk_int8.py
```

Outputs:
- `yolo26n_mtk_fp32.tflite`
- `yolo26n_mtk_int8.tflite`
