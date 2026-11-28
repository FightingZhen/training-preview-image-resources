# 昇腾模型专属训练预览镜像构建模板
#
# 将本文件复制到 preview/<模型名>/。在副本中直接替换下方用尖括号标注的占位符，
# 按模型实际需要调整源码仓、依赖安装和初始命令，形成该模型专属的 Dockerfile。
# 构建的执行目录、完整命令和目标镜像标签见同目录模型 README.md 的第 7.1 节。

# 1. 加载基础镜像
# 按 Atlas A2训练系列产品、Atlas A3训练系列产品或 Ascend 950PR&950DT系列产品，
# 以及镜像内操作系统和目标 CPU 架构选择基础镜像。在 FROM 中填写带固定标签或摘要的完整引用。
# 基础镜像应提供 CANN、Python、pip 和 Bash。
FROM <基础镜像完整引用>

# 2. 安装训练环境
# 按模型实际布局填写容器内绝对路径。同名目录占位符应替换为同一路径。
WORKDIR <容器内工作目录绝对路径>

# 2.1 安装基础框架及其他软件
# 填写与基础镜像内 CANN 配套的 PyTorch 和 TorchNPU 版本。
RUN python -m pip install --no-cache-dir \
    'torch==<PyTorch版本>' \
    'torch-npu==<TorchNPU版本>'

# 根据模型需求补装 Triton-Ascend、Transformers 或数据处理库，固定已验证的配套版本。
# 需要专用软件包索引时，按实际发布源补充 pip 索引参数。
# RUN python -m pip install --no-cache-dir '<额外Python软件包名称>==<配套版本>'
# 缺少 Git、编译器或 CMake 等系统依赖时，在拉取源码或编译前按镜像内操作系统安装。

# 2.2 从源码安装训练依赖（可选，以 FSDPTurbo 为例）
# 使用 FSDPTurbo 时，取消下方命令的注释并填入源码目录及已验证的发布标签或完整提交号。
# 先按选定版本的上游说明准备依赖，再用可编辑模式安装。安装后保留源码目录。
# https://gitcode.com/Ascend/FSDPTurbo/blob/main/docs/zh/training/install_guide.md
# RUN git clone --no-checkout -- https://gitcode.com/Ascend/FSDPTurbo.git '<FSDPTurbo源码目录绝对路径>' \
#     && git -C '<FSDPTurbo源码目录绝对路径>' checkout --detach '<FSDPTurbo发布标签或完整提交号>' \
#     && python -m pip install --no-cache-dir -e '<FSDPTurbo源码目录绝对路径>'

# 2.3 获取和安装模型训练源码
# 填写实际源码仓地址、源码版本和检出目录。涉及多个仓时，为每个仓分别填写。
RUN git clone --no-checkout -- '<训练源码仓地址>' '<训练源码目录绝对路径>' \
    && git -C '<训练源码目录绝对路径>' checkout --detach '<源码发布标签或完整提交号>'

WORKDIR <训练源码目录绝对路径>
# 示例针对可用 pip 安装的 Python 项目。按实际项目补充安装或编译步骤。
RUN python -m pip install --no-cache-dir .

# 3. 检查训练环境
# 构建时检查 Python 依赖关系，并在日志中记录框架和 NPU 适配插件版本。
RUN python -m pip check \
    && python -m pip show torch \
    && python -m pip show torch-npu

# 启动容器并挂载 NPU 后，可检查 TorchNPU 能否访问设备。
# python -c "import torch, torch_npu; assert torch.npu.is_available(), 'NPU is unavailable'"

# 4. 设置容器初始命令
# 示例默认进入 Bash。请按模型使用方式调整。若基础镜像定义了 ENTRYPOINT，请确认它能执行传入的命令。
CMD ["bash"]
