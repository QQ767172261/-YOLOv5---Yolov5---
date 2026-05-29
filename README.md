如何使用YOLOv5仓库并安装其依赖 利用Yolov5模型训练固定翼无人机数据集 通过训练出的权重，可进行识别固定翼无人机数据集图片的检测
@[toc]
以下文字及代码仅供参考。

固定翼无人机数据集，554张，yolo格式
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/04fd8998ff60443187d837737ae77a48.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1c33f3fa03144e69a77b274cd5e73f2c.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d844ede5613c4ff1aed2341b355be4b6.png)
基于YOLOv5的模型使用到固定翼无人机数据集（包含554幅图像和相应的YOLO格式标签），
准备数据、配置模型，并开始训练。假设同学你的数据结构如下：
代码示例，仅供参考。

```
fixed_wing_dataset/
├── images/
│   ├── img1.jpg
│   ├── img2.jpg
│   └── ...
└── labels/
    ├── img1.txt
    ├── img2.txt
    └── ...
```

### 一、安装依赖

首先，确保同学的已经安装了YOLOv5所需的依赖项。如果同学还没有克隆YOLOv5仓库并安装其依赖，请执行以下命令：

```bash
git clone https://github.com/ultralytics/yolov5.git
cd yolov5
pip install -r requirements.txt
```

### 二、准备数据集配置文件

你需要创建一个`data.yaml`文件来描述你的数据集结构，包括训练和验证集的路径以及类别信息。

创建一个名为`data.yaml`的文件，内容如下：

```yaml
train: ./fixed_wing_dataset/images/train  # 训练集图片路径
val: ./fixed_wing_dataset/images/val      # 验证集图片路径

nc: 1  # 类别数量，这里是1，因为我们只检测固定翼无人机
names: ['fixed-wing']  # 类别名称列表
```

请根据实际情况调整`train`和`val`路径。如果数据集没有明确区分训练集和验证集，你可以手动划分或使用脚本进行随机划分。

### 三、划分数据集（可选）

如果没有现成的训练集和验证集划分，可使用以下Python脚本来随机将数据集划分为训练集和验证集（例如80%训练，20%验证）：

```python
import os
import random
import shutil

dataset_dir = './fixed_wing_dataset'
images_dir = os.path.join(dataset_dir, 'images')
labels_dir = os.path.join(dataset_dir, 'labels')

# 创建训练和验证目录
os.makedirs(os.path.join(images_dir, 'train'), exist_ok=True)
os.makedirs(os.path.join(labels_dir, 'train'), exist_ok=True)
os.makedirs(os.path.join(images_dir, 'val'), exist_ok=True)
os.makedirs(os.path.join(labels_dir, 'val'), exist_ok=True)

# 获取所有图片文件名
image_files = [f for f in os.listdir(images_dir) if f.endswith('.jpg')]
random.shuffle(image_files)

# 划分比例
split_ratio = 0.8

# 划分数据集
split_index = int(len(image_files) * split_ratio)
train_images = image_files[:split_index]
val_images = image_files[split_index:]

# 移动图片和对应的标签到各自的目录
for phase, images in [('train', train_images), ('val', val_images)]:
    for img in images:
        shutil.move(os.path.join(images_dir, img),
                    os.path.join(images_dir, phase, img))
        label = img.replace('.jpg', '.txt')
        shutil.move(os.path.join(labels_dir, label),
                    os.path.join(labels_dir, phase, label))
```

### 四、训练模型

有了`data.yaml`文件后，就可以使用YOLOv5开始训练模型。在YOLOv5目录下运行以下命令开始训练：

```bash
python train.py --img 640 --batch 16 --epochs 100 --data data.yaml --weights yolov5s.pt
```

- `--img 640`：设置输入图像的大小为640x640。
- `--batch 16`：每个批次的图像数量。
- `--epochs 100`：训练周期数。
- `--data data.yaml`：指定之前创建的数据集配置文件。
- `--weights yolov5s.pt`：从YOLOv5的小型版本（yolov5s）开始微调。

### 五、评估与推理

训练完成后，使用训练好的权重对新的图像或视频进行目标检测。，使用以下命令进行推理：

```bash
python detect.py --source path/to/test/image.jpg --weights runs/train/exp/weights/best.pt --conf 0.25
```


