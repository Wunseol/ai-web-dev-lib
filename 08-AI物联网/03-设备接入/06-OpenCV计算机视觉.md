# OpenCV计算机视觉

> **OpenCV计算机视觉**：开源计算机视觉库，IoT视觉智能核心

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[OpenCV](https://opencv.org/)

---

## 一、OpenCV是什么

### 1.1 定义

OpenCV（Open Source Computer Vision Library）是一个开源的计算机视觉和机器学习软件库，提供2500+算法函数，覆盖图像处理、特征检测、目标跟踪、相机标定、DNN推理等核心功能。支持Python、C++、JavaScript等多语言接口，是IoT视觉智能开发的基础工具库。最新版本OpenCV 4.11+进一步增强了DNN模块和GPU加速支持。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 开源免费 | Apache 2.0许可，可商用 |
| 多语言 | Python/C++/Java/JS接口 |
| 跨平台 | Windows/Linux/macOS/Android/iOS |
| 2500+算法 | 覆盖视觉处理全流程 |
| DNN模块 | 支持ONNX/TensorFlow/PyTorch模型推理 |
| GPU加速 | CUDA/OpenCL/Vulkan加速 |
| 实时处理 | 优化的底层实现，适合嵌入式 |
| 社区活跃 | 20年+历史，全球最大视觉社区 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| IoT视觉 | 树莓派/Jetson上的视觉感知 |
| 工业检测 | 产品缺陷检测、尺寸测量 |
| 安防监控 | 运动检测、人脸识别 |
| 机器人导航 | 视觉SLAM、障碍检测 |
| 医学影像 | 图像增强、病灶检测 |
| 自动驾驶 | 车道检测、目标识别 |
| 文档处理 | OCR预处理、透视校正 |

---

## 二、核心概念

### 2.1 图像处理

OpenCV提供完整的图像处理工具链，从基础的读写、缩放、裁剪到高级的滤波、形态学操作、颜色空间转换。

| 功能 | 函数 | 说明 |
|------|------|------|
| 读写图像 | imread/imwrite | 支持JPG/PNG/BMP等格式 |
| 颜色转换 | cvtColor | BGR↔RGB↔HSV↔GRAY等 |
| 缩放旋转 | resize/warpAffine | 仿射与透视变换 |
| 高斯模糊 | GaussianBlur | 降噪和平滑 |
| 边缘检测 | Canny/Sobel/Laplacian | 多种边缘检测算法 |
| 阈值处理 | threshold/adaptiveThreshold | 二值化和自适应阈值 |
| 形态学操作 | erode/dilate/morphologyEx | 腐蚀、膨胀、开运算、闭运算 |
| 直方图 | calcHist/equalizeHist | 直方图计算和均衡化 |

### 2.2 特征检测

特征检测是计算机视觉的核心能力，用于在图像中提取关键点和描述子，支持图像匹配、目标识别和3D重建。

| 算法 | 类型 | 特点 | 适用场景 |
|------|------|------|----------|
| SIFT | 关键点+描述子 | 尺度不变，专利已过期 | 通用匹配 |
| ORB | 关键点+描述子 | 快速，免费开源 | 实时应用 |
| AKAZE | 关键点+描述子 | 非线性尺度空间 | 多场景 |
| FAST | 关键点 | 极速检测 | 实时跟踪 |
| HOG | 描述子 | 行人检测经典 | 行人/目标检测 |
| Haar | 分类器 | 人脸检测经典 | 人脸检测 |

### 2.3 目标跟踪

OpenCV提供多种目标跟踪算法，支持视频流中的持续目标追踪。

| 跟踪器 | 类 | 特点 |
|--------|-----|------|
| KCF | TrackerKCF | 核相关滤波，速度快 |
| CSRT | TrackerCSRT | 判别式尺度空间，精度高 |
| MOSSE | TrackerMOSSE | 最快，适合实时 |
| MedianFlow | TrackerMedianFlow | 适合平滑运动 |

### 2.4 DNN推理

OpenCV的DNN模块支持加载和推理深度学习模型，无需依赖PyTorch/TensorFlow运行时，适合IoT边缘部署。

| 支持格式 | 说明 |
|----------|------|
| ONNX | 通用模型交换格式 |
| TensorFlow | frozen pb / SavedModel |
| Caffe | .caffemodel |
| Darknet | YOLO权重文件 |
| Torch | .t7模型 |

### 2.5 相机标定

相机标定是3D视觉的基础，OpenCV提供完整的标定工具链，包括棋盘格角点检测、内参外参计算、畸变校正等。

| 功能 | 函数 | 说明 |
|------|------|------|
| 角点检测 | findChessboardCorners | 棋盘格角点检测 |
| 亚像素精化 | cornerSubPix | 提高角点精度 |
| 标定计算 | calibrateCamera | 计算内参和畸变系数 |
| 畸变校正 | undistort | 去除镜头畸变 |
| 透视变换 | solvePnP | 位姿估计 |

---

## 三、安装与使用

### 3.1 Python安装

```bash
pip install opencv-python
```

### 3.2 完整安装（含contrib模块）

```bash
pip install opencv-contrib-python
```

### 3.3 C++安装（Ubuntu）

```bash
sudo apt update
sudo apt install libopencv-dev python3-opencv
```

### 3.4 验证安装

```python
import cv2

print(f"OpenCV版本: {cv2.__version__}")
print(f"CUDA支持: {cv2.cuda.getCudaEnabledDeviceCount() if hasattr(cv2, 'cuda') else 'N/A'}")
```

### 3.5 基本图像处理

```python
import cv2

img = cv2.imread("input.jpg")

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

blurred = cv2.GaussianBlur(gray, (5, 5), 0)

edges = cv2.Canny(blurred, 50, 150)

cv2.imwrite("gray.jpg", gray)
cv2.imwrite("edges.jpg", edges)
```

### 3.6 特征检测与匹配

```python
import cv2

img1 = cv2.imread("image1.jpg", cv2.IMREAD_GRAYSCALE)
img2 = cv2.imread("image2.jpg", cv2.IMREAD_GRAYSCALE)

orb = cv2.ORB_create(nfeatures=1000)

kp1, des1 = orb.detectAndCompute(img1, None)
kp2, des2 = orb.detectAndCompute(img2, None)

bf = cv2.BFMatcher(cv2.NORM_HAMMING, crossCheck=True)
matches = bf.match(des1, des2)
matches = sorted(matches, key=lambda x: x.distance)

result = cv2.drawMatches(img1, kp1, img2, kp2, matches[:50], None)
cv2.imwrite("matches.jpg", result)
```

### 3.7 DNN模型推理

```python
import cv2
import numpy as np

net = cv2.dnn.readNetFromONNX("model.onnx")

img = cv2.imread("input.jpg")
blob = cv2.dnn.blobFromImage(img, 1.0 / 255.0, (640, 640), swapRB=True)

net.setInput(blob)
output = net.forward()

print(f"输出形状: {output.shape}")
```

### 3.8 相机标定

```python
import cv2
import numpy as np
import glob

chessboard_size = (9, 6)
square_size = 25.0

objp = np.zeros((chessboard_size[0] * chessboard_size[1], 3), np.float32)
objp[:, :2] = np.mgrid[0:chessboard_size[0], 0:chessboard_size[1]].T.reshape(-1, 2)
objp *= square_size

obj_points = []
img_points = []

images = glob.glob("calib_images/*.jpg")

for fname in images:
    img = cv2.imread(fname)
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

    ret, corners = cv2.findChessboardCorners(gray, chessboard_size, None)

    if ret:
        obj_points.append(objp)
        corners2 = cv2.cornerSubPix(gray, corners, (11, 11), (-1, -1),
                                     (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001))
        img_points.append(corners2)

ret, mtx, dist, rvecs, tvecs = cv2.calibrateCamera(obj_points, img_points, gray.shape[::-1], None, None)

print(f"标定误差: {ret}")
print(f"内参矩阵:\n{mtx}")
print(f"畸变系数:\n{dist}")
```

### 3.9 实时视频处理

```python
import cv2

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    edges = cv2.Canny(gray, 50, 150)

    cv2.imshow("Original", frame)
    cv2.imshow("Edges", edges)

    if cv2.waitKey(1) & 0xFF == ord("q"):
        break

cap.release()
cv2.destroyAllWindows()
```

---

## 四、与MediaPipe对比

| 维度 | OpenCV | MediaPipe |
|------|--------|-----------|
| 开发方 | Intel/开源社区 | Google |
| 定位 | 通用计算机视觉库 | AI感知Pipeline框架 |
| 图像处理 | ✅ 全面 | ❌ 有限 |
| 特征检测 | ✅ SIFT/ORB/AKAZE | ❌ |
| DNN推理 | ✅ DNN模块 | ✅ 内置模型 |
| 人脸检测 | ✅ Haar/DNN | ✅ BlazeFace |
| 人体姿态 | ❌ 需自行实现 | ✅ Pose |
| 手部追踪 | ❌ | ✅ Hands |
| 目标跟踪 | ✅ KCF/CSRT | ✅ Objectron |
| 自定义模型 | ✅ 任意ONNX模型 | ❌ 仅内置模型 |
| 边缘部署 | ✅ 树莓派/Jetson | ✅ 移动端优化 |
| 语言 | Python/C++/Java/JS | Python/C++/JS |
| 灵活性 | 高（底层操作） | 中（高层API） |
| 学习曲线 | 较陡 | 较平 |

---

## 五、适用场景

| 场景 | 推荐方案 | 说明 |
|------|----------|------|
| 图像预处理 | OpenCV | 全面的图像处理工具 |
| 工业检测 | OpenCV + DNN | 灵活的检测Pipeline |
| 人体姿态估计 | MediaPipe | 开箱即用的高精度模型 |
| 手势识别 | MediaPipe Hands | 实时21关键点追踪 |
| 特征匹配 | OpenCV ORB/SIFT | 成熟的特征检测算法 |
| 相机标定 | OpenCV | 完整的标定工具链 |
| IoT边缘视觉 | OpenCV + DNN | 轻量推理，嵌入式友好 |
| 实时视频分析 | OpenCV + MediaPipe | 结合两者优势 |

---

## 六、学习资源

- [OpenCV官网](https://opencv.org/)
- [OpenCV官方文档](https://docs.opencv.org/)
- [OpenCV GitHub](https://github.com/opencv/opencv)
- [OpenCV-Python教程](https://docs.opencv.org/master/d6/d00/tutorial_py_root.html)
- [Learn OpenCV](https://learnopencv.com/)
- [OpenCV中文教程](https://www.w3cschool.cn/opencv/)

---

[← 上一篇](05-ESP-IDF开发框架.md) | [返回目录](../README.md) | [下一篇 →](07-YOLO目标检测.md)
