Download relevant Weights here:
https://drive.google.com/drive/folders/18MqaMUk8Lhn4EubUblOTmskwcoxm7LUM?usp=sharing 

###### How to run each model individually (docs/run_yolox.md, docs/run_hrnet.md, docs/run_tsstg.md)

CLI (minimal runnable examples):
- YOLOX
```
python tools/detect.py -f yolox/exp/yolox_base.py -c yolox_s.pth \
  --source imgs/ --conf 0.01 --nms 0.65 --device cuda:0 --save
```
- HRNet (MMPose)
```
python tools/pose.py --det results/dets.json \
  --pose-cfg mmpose/configs/.../hrnet_w32_ap10k_256x256.py \
  --pose-ckpt hrnet_w32_ap10k_256x256-18aac840_20211029.pth \
  --save poses.json
```
- TS-STGCN
```
python tools/action.py --poses poses.json \
  --weights ckpt/tsstg-model.pth --device cuda:0 --save actions.json
```

