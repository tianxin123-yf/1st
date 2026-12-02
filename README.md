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
<img width="982" height="584" alt="image" src="https://github.com/user-attachments/assets/c7a78c32-6dd6-4dc1-8a69-df1deb1bc5f5" />
<img width="1182" height="526" alt="image" src="https://github.com/user-attachments/assets/4f64f65e-ae38-4f6e-9425-264f7fd297ca" />

2、con da的基本操作与OpenCV的安装
3、conda create -n [env_name] python==[version] 创建虚拟环境并制定python版本。
<img width="1370" height="516" alt="image" src="https://github.com/user-attachments/assets/bcb71ea7-3e35-40bf-8aca-fc9677be8ee0" />
 activate cv 进入创建的虚拟环境， pip install opencv-python 安装OpenCV。演示如下：
<img width="1338" height="538" alt="image" src="https://github.com/user-attachments/assets/704f885e-2a1c-454c-8515-6b3da410c414" />
显示出版本号，说明安装成功。

4、GPU加速环境配置
1. nvidia-smi 显示显卡状态信息，如下：
<img width="1378" height="184" alt="image" src="https://github.com/user-attachments/assets/4244bd9a-6770-4674-a0aa-12d7b80c0daa" />
在 PowerShell 的 conda (base) 环境中执行nvidia-smi查看显卡信息，终端返回CommandNotFoundException错误，提示无法识别该命令。经排查，本机未配备 NVIDIA 显卡，而nvidia-smi是 NVIDIA 显卡驱动配套工具，仅 NVIDIA 显卡环境可调用。因此本次实验无法启用 CUDA GPU 加速，实验全部计算任务改用 CPU 完成。
2. 在NVIDIA官网下载对应版本的CUDA Toolkit及cuDNN并安装，这里不在进行演示。以下为验证CUDA是否安装成功（cuDNN不能单独运行，后面结合Pytorch验证，这里不做验证）：
<img width="1208" height="238" alt="image" src="https://github.com/user-attachments/assets/8c8fcc3a-3f1e-4d0f-bdc9-a8b52f8d89d3" />

5、PyTorch安装
1. 结合CPU版本至PyTorch官网选择对应版本进行下载，页面如下：
<img width="1442" height="656" alt="image" src="https://github.com/user-attachments/assets/7b214849-fffa-482e-b30f-efd02977f341" />
conda list pytorch 可以看到已经成功安装，信息如下：
<img width="1228" height="222" alt="image" src="https://github.com/user-attachments/assets/c6b84bc4-7b6e-420f-bd32-c082d2a762bd" />
2.PyTorch GPU加速环境验证
  torch.cuda.is_available() 、 torch.backends.cudnn.is_available() 结果进行验证，信息如下：
<img width="1372" height="510" alt="image" src="https://github.com/user-attachments/assets/624724a4-a143-4ec1-b347-cece760b8469" />
在 conda 虚拟环境cv中安装了 CPU 版本的 PyTorch（torch=2.12.1+cpu、torchvision=0.27.1+cpu）。进入 Python 交互环境，执行torch.cuda.is_available()，返回False，说明当前环境不支持 CUDA。 
截图中的SyntaxError: invalid syntax并非代码逻辑错误，是输入时重复粘贴了 Python 提示符>>>，把>>>一并粘贴进解释器，Python 无法识别该符号，从而报语法错误，不代表 PyTorch 安装异常。

验证通过！

三、实验结果分析

1. 环境搭建结果：成功创建名为cv的 Anaconda 虚拟环境，指定 Python 版本，在环境内部完成 OpenCV、CPU 版 PyTorch 与 torchvision 库的安装，通过导入库、打印版本号完成基础可用性校验，开发环境搭建完成。
2. CUDA 验证结果：调用torch.cuda.is_available()返回False。该结果由两方面共同导致：第一本机硬件没有 NVIDIA 独立显卡，缺少 CUDA 运行的硬件基础；第二安装的是 CPU 版本 PyTorch，本身不具备调用 GPU 的能力。该结果属于硬件限制下的正常现象，不是 PyTorch 安装损坏。
3. 报错问题分析：实验过程出现的SyntaxError: invalid syntax，属于操作输入错误，不是库文件损坏。复制交互式示例代码的时候，要注意过滤掉`>>>`提示符，直接复制有效代码部分。如果忽略该问题，会误判库安装失败。
4. 环境可用性结论：虽然本设备不支持 GPU 硬件加速，但 CPU 版本的 OpenCV、PyTorch 可以正常完成课程内小规模实验，例如 MNIST 手写数字训练、图像读取变换等任务，能够满足课程实验的学习需求；大模型训练会存在速度慢的问题。

四、实验总结
1. 本次实验属于计算机视觉课程的前置基础实验，核心任务不是算法编程，而是搭建整套软件运行环境。环境配置是深度学习实验的起点，如果环境出现问题，后续所有代码都无法正常运行。
2. 通过实操熟悉 Anaconda 虚拟环境的完整工作流程：创建、激活、查看已安装包。理解虚拟环境的优势，多个项目可以拥有独立的依赖，避免全局环境包版本混乱冲突，养成新项目新建虚拟环境的习惯。
3. 学习了 GPU 加速整套配置的知识，明白 GPU 加速是硬件、驱动、CUDA Toolkit、cuDNN、PyTorch 版本多方匹配的结果，缺一不可。本电脑硬件限制无法使用 CUDA，只能使用 CPU 开展实验，也分清 CPU 版本与 GPU 版本 PyTorch 的适用场景。
4. 掌握 OpenCV、PyTorch 的安装与验证方法，学会使用torch.cuda.is_available()判断 GPU 是否可用；同时学会区分不同类型报错，分清是库安装错误、代码逻辑错误，还是复制粘贴带来的输入错误，提升排查环境问题的能力。
5. 区分`conda`和`pip`工具的区别，conda 适合管理 Python 解释器、多平台依赖；pip 在安装 Python 第三方库时速度更快。后续实验会继续使用本次搭建的 cv 虚拟环境，完成卷积神经网络训练、图像处理等实验
