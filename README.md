计算机视觉实验一：计算机视觉库的安装

一、实验目的
1. 熟练掌握 Anaconda 软件的使用，理解虚拟环境的作用，掌握虚拟环境创建、激活、管理的操作方法，学会利用虚拟环境隔离不同项目的依赖包，解决不同项目库版本冲突的问题。
2. 掌握 OpenCV、PyTorch、torchvision 等计算机视觉常用库的安装方式，区分conda与pip两种包管理工具的使用场景。
3. 理解 CPU 版本与 GPU 版本 PyTorch 的区别，了解 GPU 加速需要的硬件条件：NVIDIA 显卡、显卡驱动、CUDA Toolkit、cuDNN，熟悉整套 GPU 环境的配置逻辑。
4. 掌握 PyTorch 环境可用性验证方法，能够通过 API 接口判断 CUDA、cuDNN 是否可以正常调用。
5. 学会识别、排查环境搭建过程中的常见问题，例如命令不存在报错、复制粘贴带入提示符产生的语法错误、版本不匹配等问题，独立完成计算机视觉开发环境的搭建，为后续 LeNet‑5 网络、图像预处理等计算机视觉实验做好软件环境准备。实验开发环境。

二、实验内容
1、Anaconda的安装及配置
 较为简单，不再进行阐述。演示如下：


2、con da的基本操作与OpenCV的安装
3、1. conda create -n [env_name] python==[version] 创建虚拟环境并制定python版本。

2. activate cv 进入创建的虚拟环境， pip install opencv-python 安装OpenCV。演示如下：


显示出版本号，说明安装成功。
3、GPU加速环境配置
1. nvidia-smi 显示显卡状态信息，如下：

在 PowerShell 的 conda (base) 环境中执行nvidia-smi查看显卡信息，终端返回CommandNotFoundException错误，提示无法识别该命令。经排查，本机未配备 NVIDIA 显卡，而nvidia-smi是 NVIDIA 显卡驱动配套工具，仅 NVIDIA 显卡环境可调用。因此本次实验无法启用 CUDA GPU 加速，实验全部计算任务改用 CPU 完成。
2. 在NVIDIA官网下载对应版本的CUDA Toolkit及cuDNN并安装，这里不在进行演示。以下为验证CUDA是否安装成功（cuDNN不能单独运行，后面结合Pytorch验证，这里不做验证）：

4、PyTorch安装
1. 结合CPU版本至PyTorch官网选择对应版本进行下载，页面如下：


conda list pytorch 可以看到已经成功安装，信息如下：

2.PyTorch GPU加速环境验证
  torch.cuda.is_available() 、 torch.backends.cudnn.is_available() 结果进行验证，信息如下：

在 conda 虚拟环境cv中安装了 CPU 版本的 PyTorch（torch=2.12.1+cpu、torchvision=0.27.1+cpu）。进入 Python 交互环境，执行torch.cuda.is_available()，返回False，说明当前环境不支持 CUDA。 
截图中的SyntaxError: invalid syntax并非代码逻辑错误，是输入时重复粘贴了 Python 提示符>>>，把>>>一并粘贴进解释器，Python 无法识别该符号，从而报语法错误，不代表 PyTorch 安装异常。

验证通过！
三、实验结果分析
本次实验成功搭建cv虚拟环境，完成 CPU 版本 PyTorch、torchvision 计算机视觉库的安装。验证代码torch.cuda.is_available()返回False，原因为本机无 NVIDIA 显卡，且安装的是 CPU 版 PyTorch，不支持 CUDA 加速。实验中出现的SyntaxError是粘贴代码时带入>>>提示符引发的输入错误，并非库安装故障。整体环境搭建成功，可在 CPU 上开展后续计算机视觉相关实验。

四、实验总结
1. 此次实验较为基础，主要是后续CV实验搭建实验环境。
2. 熟悉了Anaconda虚拟环境管理的基本操作。
3. 结合CUDA与cuDNN配置了GPU加速环境，为深层网络的高效训练奠定了基础。
