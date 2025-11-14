# 面向高价值区域的双网络医学图像分割

# Requirements

此代码库基于 PyTorch 2.0.0、CUDA 12.2 和 Python 3.9.0 构建。我们论文中的所有实验均在 NVIDIA GeForce RTX 3090 GPU 上进行。

# 数据集

数据可以从 [ACDC](https://github.com/HiLab-git/SSL4MIS/tree/master/data/ACDC) 和 [Brats](https://github.com/HiLab-git/SSL4MIS/tree/master/data/BraTS2019)获取。

# 训练

python train_HVASS_acdc.py --root_path "./data/ACDC" --gpu "0"

python train_ALHVR_brats.py --root_path "./data/BraTS2019" --gpu "0"

# 测试

python test_acdc.py

python test_brats.py
