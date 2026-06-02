# YOLO目标检测

> **YOLO目标检测**：实时目标检测算法，Ultralytics YOLOv8/v11

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Ultralytics](https://docs.ultralytics.com/)

---

## 一、YOLO是什么

### 1.1 定义

YOLO（You Only Look Once）是一系列实时目标检测算法，由Joseph Redmon于2015年首次提出。核心思想是将检测任务转化为单次回归问题，一次前向传播同时预测目标位置和类别，实现极高的检测速度。Ultralytics YOLOv8/v11是当前最新版本，支持目标检测、实例分割、图像分类、姿态估计等多种视觉任务，是IoT视觉智能和边缘AI部署的首选方案。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 实时检测 | 单阶段检测，FPS远超两阶段方法 |
| 多任务 | 检测/分割/分类/姿态估计/追踪 |
| Anchor-free | YOLOv8+无锚框设计，简化训练 |
| 易用性 | pip install即可使用，API简洁 |
| 预训练模型 | COCO 80类预训练，开箱即用 |
| 边缘部署 | 支持ONNX/TensorRT/NCNN/OpenVINO导出 |
| 训练简单 | 自定义数据集训练流程完善 |
| 社区活跃 | Ultralytics生态，持续更新 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| 安防监控 | 人员/车辆检测与追踪 |
| 工业质检 | 产品缺陷检测与分类 |
| 自动驾驶 | 行人/车辆/交通标志检测 |
| 机器人视觉 | 目标识别与抓取定位 |
| 医学影像 | 病灶检测与分割 |
| 零售分析 | 商品识别与客流统计 |
| 农业检测 | 作物病虫害检测 |

---

## 二、核心概念

### 2.1 单阶段检测

YOLO采用单阶段检测策略，将输入图像划分为S×S网格，每个网格单元同时预测边界框和类别概率。相比Faster R-CNN等两阶段方法（先提取候选区域再分类），YOLO一次前向传播完成所有预测，速度优势显著。

| 方法类型 | 代表算法 | 流程 | 速度 | 精度 |
|----------|----------|------|------|------|
| 两阶段 | Faster R-CNN | 提案→分类 | 慢 | 高 |
| 单阶段 | YOLO | 直接回归 | 快 | 中高 |
| 单阶段 | SSD | 多尺度直接预测 | 中 | 中 |

### 2.2 Anchor-free

YOLOv8开始采用Anchor-free设计，不再依赖预定义的锚框（Anchor），而是直接预测目标中心点和宽高。这简化了训练流程，避免了对数据集进行锚框聚类，同时提升了小目标和不同长宽比目标的检测效果。

### 2.3 模型规模

Ultralytics提供5种规模的模型，从Nano到Extra Large，在速度和精度之间灵活选择。

| 模型 | 参数量 | FLOPs | COCO mAP | 速度(T4) | 适用场景 |
|------|--------|-------|----------|----------|----------|
| YOLOv8n | 3.2M | 8.7G | 37.3 | 130 FPS | 嵌入式/移动端 |
| YOLOv8s | 11.2M | 28.6G | 44.9 | 85 FPS | 边缘设备 |
| YOLOv8m | 25.9M | 78.9G | 50.2 | 50 FPS | 通用场景 |
| YOLOv8l | 43.7M | 165.2G | 52.9 | 30 FPS | 高精度需求 |
| YOLOv8x | 68.2M | 257.8G | 54.7 | 20 FPS | 极致精度 |

### 2.4 训练部署流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    YOLO 训练部署流程                              │
├─────────────────────────────────────────────────────────────────┤
│  数据准备                                                        │
│  ├── 图像采集与标注（YOLO格式）                                   │
│  ├── data.yaml 数据集配置                                        │
│  └── 训练/验证/测试集划分                                        │
├─────────────────────────────────────────────────────────────────┤
│  模型训练                                                        │
│  ├── yolo train model=yolov8n.pt data=data.yaml                 │
│  ├── 超参数调优（lr/epochs/batch_size）                          │
│  └── 数据增强（mosaic/mixup/flip）                               │
├─────────────────────────────────────────────────────────────────┤
│  模型验证                                                        │
│  ├── yolo val model=best.pt                                     │
│  ├── mAP/FPS/混淆矩阵                                           │
│  └── 误差分析                                                    │
├─────────────────────────────────────────────────────────────────┤
│  模型导出                                                        │
│  ├── ONNX：通用推理格式                                          │
│  ├── TensorRT：NVIDIA GPU加速                                    │
│  ├── NCNN：移动端推理                                            │
│  ├── OpenVINO：Intel CPU/VPU加速                                 │
│  └── CoreML：Apple设备推理                                       │
├─────────────────────────────────────────────────────────────────┤
│  部署推理                                                        │
│  ├── Python API                                                 │
│  ├── C++部署                                                    │
│  └── 边缘设备（Jetson/RPi/手机）                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 三、安装与使用

### 3.1 安装Ultralytics

```bash
pip install ultralytics
```

### 3.2 验证安装

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
results = model("https://ultralytics.com/images/bus.jpg")
print(f"检测到 {len(results[0].boxes)} 个目标")
```

### 3.3 目标检测

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")

results = model("image.jpg")

for result in results:
    for box in result.boxes:
        cls_id = int(box.cls[0])
        conf = float(box.conf[0])
        x1, y1, x2, y2 = box.xyxy[0].tolist()
        cls_name = result.names[cls_id]
        print(f"{cls_name}: {conf:.2f} [{x1:.0f}, {y1:.0f}, {x2:.0f}, {y2:.0f}]")

result.save("output.jpg")
```

### 3.4 实例分割

```python
from ultralytics import YOLO

model = YOLO("yolov8n-seg.pt")

results = model("image.jpg")

for result in results:
    if result.masks is not None:
        for i, mask in enumerate(result.masks):
            cls_name = result.names[int(result.boxes[i].cls[0])]
            print(f"分割区域: {cls_name}, 像素数: {mask.data.sum().item()}")

result.save("output_seg.jpg")
```

### 3.5 姿态估计

```python
from ultralytics import YOLO

model = YOLO("yolov8n-pose.pt")

results = model("person.jpg")

for result in results:
    if result.keypoints is not None:
        for kp in result.keypoints:
            points = kp.xy[0].tolist()
            print(f"关键点数量: {len(points)}")

result.save("output_pose.jpg")
```

### 3.6 自定义数据集训练

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")

results = model.train(
    data="custom_data.yaml",
    epochs=100,
    imgsz=640,
    batch=16,
    lr0=0.01,
    device="0",
    project="my_project",
    name="train_exp",
)
```

数据集配置文件 `custom_data.yaml`：

```yaml
path: ./datasets/custom
train: images/train
val: images/val

nc: 3
names:
  0: defect_a
  1: defect_b
  2: defect_c
```

### 3.7 模型导出

```python
from ultralytics import YOLO

model = YOLO("best.pt")

model.export(format="onnx", imgsz=640, simplify=True)

model.export(format="engine", imgsz=640, half=True)

model.export(format="ncnn", imgsz=640)

model.export(format="openvino", imgsz=640)
```

### 3.8 视频检测

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")

results = model.track(
    source="video.mp4",
    show=True,
    conf=0.5,
    iou=0.5,
    persist=True,
)
```

### 3.9 摄像头实时检测

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")

results = model.predict(
    source=0,
    show=True,
    conf=0.5,
    stream=True,
)

for result in results:
    boxes = result.boxes
    print(f"检测到 {len(boxes)} 个目标")
```

---

## 四、与其他检测模型对比

| 维度 | YOLOv8 | RT-DETR | DINO | Faster R-CNN |
|------|--------|---------|------|--------------|
| 开发方 | Ultralytics | Baidu | IDEA | Facebook |
| 检测方式 | 单阶段 | 实时DETR | DETR变体 | 两阶段 |
| COCO mAP | 54.7 (x) | 54.8 (x) | 63.2 | 42.0 |
| FPS (T4) | 20-130 | 30-100 | ~5 | ~5 |
| Anchor-free | ✅ | ✅ | ✅ | ❌ |
| 实例分割 | ✅ | ❌ | ❌ | ✅ (Mask) |
| 姿态估计 | ✅ | ❌ | ❌ | ❌ |
| 训练难度 | 低 | 中 | 高 | 中 |
| 部署友好 | ✅ | 中 | 难 | 中 |
| 边缘部署 | ✅ | 有限 | ❌ | 有限 |
| 生态工具 | Ultralytics Hub | PaddleDetection | Detrex | Detectron2 |

---

## 五、适用场景

| 场景 | 推荐模型 | 说明 |
|------|----------|------|
| 嵌入式实时检测 | YOLOv8n | 最小最快，适合Jetson Nano |
| 通用目标检测 | YOLOv8s/m | 速度与精度平衡 |
| 高精度检测 | YOLOv8l/x | 精度优先 |
| 实例分割 | YOLOv8-seg | 检测+像素级分割 |
| 人体姿态 | YOLOv8-pose | 17关键点估计 |
| 目标追踪 | YOLOv8 + BoT-SORT | 视频持续追踪 |
| 工业缺陷 | YOLOv8n微调 | 少样本自定义训练 |
| 端侧部署 | YOLOv8n + NCNN | 手机/树莓派推理 |

---

## 六、学习资源

- [Ultralytics官方文档](https://docs.ultralytics.com/)
- [Ultralytics GitHub](https://github.com/ultralytics/ultralytics)
- [YOLOv8论文](https://arxiv.org/abs/2305.09944)
- [Ultralytics Hub](https://hub.ultralytics.com/)
- [YOLO标注工具](https://www.cvat.ai/)
- [Roboflow数据集](https://roboflow.com/)

---

[← 上一篇](06-OpenCV计算机视觉.md) | [返回目录](../README.md)
