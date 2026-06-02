# 水稻病害检测数据集（7000 张图片已划分）| AI 训练适用于目标检测任务

> 涵盖 7000 张图像的水稻叶部病害目标检测数据集，已完成格式化、标注与 train/val/test 划分，可直接用于 YOLO、PP-YOLO、SSD、Faster R-CNN 等框架的训练与部署。

## 数据集获取

> 链接：<https://pan.baidu.com/s/1anVJzZmLaeJfdjz5mUwVPA?pwd=96f7>
>
> 提取码：`96f7`（复制后打开百度网盘 App 操作更方便）

## 效果展示

![水稻病害检测效果图](https://i-blog.csdnimg.cn/direct/81864ffd2d91434793fa38a1d5f18380.png)

## 数据集概述

| 项目 | 内容 |
| --- | --- |
| 图像总量 | 7000+ |
| 标注格式 | YOLO 格式（可转换为 COCO / Pascal VOC） |
| 类别数量 | 3 类 |
| 场景来源 | 农业科研基地 / 农田现场 / 真实光照条件 |
| 图像类型 | 高清 RGB 图像 |
| 分辨率 | 640×640、1024×1024 不等（已统一预处理） |

### 数据划分

- train：5600（80%）
- val：700（10%）
- test：700（10%）

### 目录结构

```
dataset/
 ├── images/
 │    ├── train/
 │    ├── val/
 │    └── test/
 └── labels/
      ├── train/
      ├── val/
      └── test/
```

## 类别说明（3 类）

| 类别名称 | 中文名称 | 病斑特征描述 | 样本量 |
| --- | --- | --- | --- |
| bacterial_leaf_blight | 细菌性叶斑病 | 叶片出现水浸状斑点，边缘黄化 | ~2400 |
| brown_spot | 褐斑病 | 圆形至不规则褐色病斑，叶面明显退色 | ~2300 |
| leaf_mold | 叶霉病 | 叶背出现黑色或深绿色霉状物 | ~2300 |

## 数据特点

- 每张图像中病斑位置进行了精确框选
- 场景包含不同光照、拍摄角度、叶片形态、病变发展程度
- 保留背景信息，便于增强模型识别鲁棒性

## 适用场景

| 场景类型 | 推荐用途 |
| --- | --- |
| 农业 AI 模型训练 | 构建田间病害实时监测系统 |
| 智慧农田无人机巡检 | 自动病害识别与喷洒决策 |
| 农业教学与科研分析 | 病害特征提取与模式研究 |
| 视觉模型评测 | 对比不同架构目标检测性能 |

特别适合部署到移动端（Android / iOS）、边缘设备（Jetson / Ascend / FPGA）及无人机图像识别系统。

## 快速开始（以 YOLOv8 为例）

`data.yaml` 示例：

```yaml
train: dataset/images/train
val: dataset/images/val

nc: 3
names: ['bacterial_leaf_blight', 'brown_spot', 'leaf_mold']
```

训练命令：

```bash
yolo detect train model=yolov8s.pt data=data.yaml epochs=100 imgsz=640
```

训练完成后即可得到可部署推理模型 `best.pt`。

## 结语

本数据集具有真实场景、标注精细、多样性强、可直接用于训练等优势，能够帮助研究者、工程师与农业从业者在智慧农业领域快速落地病害识别模型。
