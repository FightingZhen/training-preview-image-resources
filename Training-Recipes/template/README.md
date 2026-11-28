# 模板使用前必读（正式文档需删除本章节内容）

**归档**

- 将本模板复制到 `preview/<模型名>/`，作为该模型的 `README.md`。
- 将该模型的 Dockerfile 与 `README.md` 同级归档。

**按章填写**

- 第 1.2 节按 NPU 型号和镜像内操作系统列出已发布的镜像。全文统一使用设备全称，例如 Atlas A2训练系列产品、Atlas A3训练系列产品、Ascend 950PR&950DT系列产品。
- 第 2.2 节按 NPU 型号分别填写宿主机固件和驱动的配套版本。同一模型各镜像的内置软件原则上使用相同版本，共用版本只填一次，有差异的组件按实际版本分行注明对应镜像和原因。
- 第 3.1 节填写模型规格和开源地址。
- 第 3.2 节为每组已验证的部署规模填写第 5 章对应的小节号和启动示例标题。
- 第 3.3 节仅保留已验证的框架和特性。
- 第 4.1 节注明本案例所用数据集的来源和版本。
- 第 4.2 节以 `发布方/仓库名` 标识所用模型变体的权重仓库，权重版本填写发布方的固定标签，无固定标签时填写对应的完整提交号。
- 第 4.3 节列出训练所需的宿主机目录、容器内挂载路径及读写权限。
- 第 5 章按部署规模和 NPU 型号给出已验证的完整容器启动命令，启动参数因训练场景而异时分别列出。
- 第 6 章将占位内容替换为已验证的容器内训练启动命令，注明对应的训练场景及部署规模。
- 第 7 章给出可在指定目录直接执行的构建命令。

**发布前核对**

- 替换方括号占位符时，删除前后多余的空格，保留排版和命令所需的空格。
- 补全标有“待补链接”的 URL 后，仅保留内层 Markdown 链接。
- 各表末行的 `[其他]` 供按需增行，填入实际条目后去掉标记，无补充项时删除整行。
- 删除本章、其他编写提示及不适用的条目和示例。

# [模型名称] 模型训练预览镜像使用与构建指导书

## 1. 镜像概述

### 1.1 镜像使用前必读

1. 本镜像为开源大模型 [模型名称] 的专属训练预览镜像，支持 [预训练/全参微调/LoRA 微调/强化学习/其他] 训练任务。
2. 请根据训练服务器的 NPU 型号和所需的镜像内操作系统，在第 1.2 节选择对应的镜像。
3. 本镜像供参考使用。使用者应遵守镜像及开源模型的许可条款，并自行承担商业使用的风险。在适用法律允许的范围内，镜像提供方不对使用者的商业行为及其后果承担责任。

### 1.2 镜像基本信息

[模型名称] 模型专属训练预览镜像的发布地址如下，用户可根据网络环境选择相应仓库。

- \[待补链接 [AscendHub 镜像仓库]([AscendHub仓库URL])\]
- \[待补链接 [Quay.io 镜像仓库]([Quay仓库URL])\]
- \[待补链接 [Docker Hub 镜像仓库]([DockerHub仓库URL])\]

下表按适用的 NPU 型号和镜像内操作系统列出镜像。对于同一组合，x86 与 Arm 平台使用同一镜像名称和标签。同一模型的不同镜像原则上使用相同版本的内置软件，个别组件的版本差异及原因见第 2.2 节。

| 完整镜像名称（含标签 tag） | 镜像版本 | 适用 NPU 型号 | 镜像内操作系统 |
| ---- | ---- | ---- | ---- |
| `[仓库地址A]:[标签A]` | [镜像发布版本] | [NPU 型号A] | [发行版及版本A] |
| `[仓库地址B]:[标签B]` | [镜像发布版本] | [NPU 型号B] | [发行版及版本B] |
| `[仓库地址C]:[标签C]` | [镜像发布版本] | [NPU 型号C] | [发行版及版本C] |

在运行 Docker 的昇腾服务器（宿主机）上，将 `IMAGE` 设为所选行的完整镜像名称并拉取镜像。以下以第一行为例，第 5 章在同一 Bash 会话中使用该变量。

```bash
IMAGE='[仓库地址A]:[标签A]'
docker pull "$IMAGE"
```

## 2. 镜像内软件版本信息介绍

### 2.1 【使用镜像前】固件 / 驱动版本检查

在宿主机查询 NPU ID，再按实际 ID 查询板卡信息。以下以 NPU ID `0` 为例。

```bash
npu-smi info -l
npu-smi info -t board -i 0
```

查询结果中的 `Software Version` 和 `Firmware Version` 分别为驱动和固件版本，具体字段以该机型的驱动手册为准。请根据实际 NPU 型号和第 2.2 节中所选镜像对应的 CANN 版本，通过[昇腾版本配套查询助手](https://www.hiascend.com/zh/developer/download/compatibility)核对宿主机固件与驱动的兼容范围。

### 2.2 软件版本信息表

同一模型各镜像的内置软件原则上保持版本一致。存在差异的组件按实际版本分行列出，标注“版本差异”，并注明第 1.2 节中对应的完整镜像名称和差异原因。宿主机固件和驱动的配套版本按 NPU 型号列出。

| 组件 | 版本 | 适用范围 | 说明 |
| ---- | ---- | ---- | ---- |
| NPU 固件 | [配套固件版本] | 宿主机上的 [NPU 型号] | NPU 设备固件 |
| NPU 驱动 | [配套驱动版本] | 宿主机上的 [NPU 型号] | 安装在宿主机上 |
| CANN | [CANN 版本] | 全部镜像 | 昇腾异构计算架构 |
| Python | [Python 版本] | 全部镜像 | 镜像内用于运行训练脚本的解释器 |
| PyTorch | [PyTorch 版本] | 全部镜像 | 深度学习框架 |
| TorchNPU | [TorchNPU 版本] | 全部镜像 | PyTorch 昇腾 NPU 适配插件 |
| [存在版本差异的组件] | [实际版本] | `[第 1.2 节中对应的完整镜像名称]` | 版本差异（[原因]） |
| [其他] [组件名称] | [组件版本] | [适用范围] | [用途或版本差异说明] |

## 3. 镜像支持场景介绍

### 3.1 支持模型介绍

本预览镜像适用于开源大模型 [模型名称]，模型规格为 [参数规模或模型变体]。模型介绍和配置文件可通过\[待补链接 [模型开源地址]([模型开源地址URL])\]查阅。

### 3.2 支持设备介绍

本模型的训练预览镜像覆盖 [Atlas A2训练系列产品/Atlas A3训练系列产品/Ascend 950PR&950DT系列产品/其他]。各镜像支持的部署规模相同，已验证的配置及对应的容器启动示例见下表。

| 节点数 | 每节点 NPU 卡数 | 第 5 章对应的启动示例 |
| ---- | ---- | ---- |
| [第一组节点数] | [第一组每节点 NPU 卡数] | [小节号及启动示例标题] |
| [第二组节点数] | [第二组每节点 NPU 卡数] | [小节号及启动示例标题] |
| [其他] [节点数] | [每节点 NPU 卡数] | [小节号及启动示例标题] |

### 3.3 支持特性介绍

下表列出 [模型名称] 在 [训练场景] 下已验证的特性，适用于本模型的所有训练预览镜像。

| 类别 | 特性 |
| ---- | ---- |
| 训练场景 | [预训练/全参微调/LoRA 微调/强化学习/其他] |
| 序列长度 | [1k/2k/4k/8k/16k/32k/64k/128k/256k/其他] |
| 数据场景 | [定长数据/Pack 数据/变长数据/多模态数据/Remove Padding（TND）/Dynamic Batch Size/其他] |
| 切分策略 | [TP/PP/EP/CP/其他] |
| 混合精度 | [BF16/FP16/其他已验证格式] |
| 训练框架 | [MindSpeed-Bridge/FSDPTraining/VeOmni/verl/slime-ascend/其他] |
| 训练支持特性 | [已验证的训练特性] |
| 推理框架 | vLLM-Ascend、SGLang |
| 推理支持特性 | [已验证的推理特性] |
| 权重转换方式 | [权重格式及转换工具] |
| 训推一致性策略 | [Routing Replay/其他] |
| [其他特性类别] | [已验证的特性] |

## 4. 数据准备

### 4.1 数据集准备

本预览镜像适用的数据集为 [数据集名称]。请从数据集发布方获取数据，并遵守相应许可协议。

#### 4.1.1 数据集获取与处理

请从\[待补链接 [数据集发布页]([数据集下载URL])\]获取 [数据集版本] 的数据文件。

[填写该版本数据集的获取方式。]

数据集可直接使用时，按第 4.3 节将 `DATA_DIR` 设为已下载数据文件所在目录的宿主机绝对路径。如需预处理，`DATA_DIR` 使用第 4.1.2 节设置的结果目录。训练容器将该目录只读挂载到 `/data`。

#### 4.1.2 数据集预处理

执行环境为 [宿主机或容器]。在宿主机上，将 `RAW_DATA_DIR` 和 `DATA_DIR` 分别设为原始数据目录和结果目录的绝对路径。请单独创建结果目录，并确保运行预处理的用户可写。

在容器内处理时，用以下两行替换第 5 章启动命令中挂载到 `/data` 的一行。预处理命令从 `/input` 读取数据，将结果写入 `/output`。

```text
  -v "$RAW_DATA_DIR:/input:ro" \
  -v "$DATA_DIR:/output:rw" \
```

[保留实际执行环境对应的说明，填写预处理命令。若需词表等其他输入，注明其路径。]

### 4.2 权重文件准备

请按下表指定的仓库和权重版本获取初始权重。

| 权重仓库（发布方/仓库名） | 权重版本（revision） | 权重文件格式 |
| ---- | ---- | ---- |
| `[发布方]/[权重仓库名]` | `[权重发布标签或完整提交号]` | `[文件格式]` |
| [其他] `[发布方]/[权重仓库名]` | `[权重发布标签或完整提交号]` | `[文件格式]` |

#### 4.2.1 权重下载

可从\[待补链接 [权重下载页]([权重下载URL])\]获取上表指定版本的初始权重。

[填写获取方式。若使用下载命令，请指定与表中一致的发布标签或提交号。]

权重可直接使用时，按第 4.3 节将 `WEIGHT_DIR` 设为已下载权重文件所在目录的宿主机绝对路径。如需转换或其他预处理，`WEIGHT_DIR` 使用第 4.2.2 节设置的结果目录。训练容器将该目录只读挂载到 `/weights`。

#### 4.2.2 权重预处理

执行环境为 [宿主机或容器]。在宿主机上，将 `RAW_WEIGHT_DIR` 和 `WEIGHT_DIR` 分别设为原始权重目录和结果目录的绝对路径。请单独创建结果目录，并确保运行预处理的用户可写。

在容器内处理时，用以下两行替换第 5 章启动命令中挂载到 `/weights` 的一行。预处理命令从 `/input` 读取权重，将结果写入 `/output`。

```text
  -v "$RAW_WEIGHT_DIR:/input:ro" \
  -v "$WEIGHT_DIR:/output:rw" \
```

[保留实际执行环境对应的说明，填写权重转换或其他预处理命令。]

### 4.3 镜像配置参数介绍

启动训练容器前，请按下表设置本次任务所需的宿主机路径变量。若无需挂载表中的某个目录，请从第 5 章的启动命令中删去该目录对应的 `-v` 参数。

| 宿主机路径变量 | 容器内挂载路径 | 参数用途 |
| ---- | ---- | ---- |
| `DATA_DIR` | `/data` | 训练或验证数据集，只读 |
| `WEIGHT_DIR` | `/weights` | 初始模型权重，只读 |
| `CHECKPOINT_DIR` | `/checkpoints` | 检查点保存位置，读写 |
| `LOG_DIR` | `/logs` | 运行日志保存位置，读写 |
| [其他] `[宿主机路径变量]` | `[容器内挂载路径]` | [填写用途和读写权限，并更新下方路径示例及第 5 章对应的挂载参数。] |

需要保存检查点或日志时，请在训练脚本或配置文件中将检查点写入 `/checkpoints`，将日志写入 `/logs`。这些文件分别保存在宿主机的 `CHECKPOINT_DIR` 和 `LOG_DIR` 中。第 5 章的启动命令使用 `--rm`，容器退出时，保存在容器自身可写层中的文件会随容器删除。

在宿主机将以下示例值改为实际的绝对路径。`DATA_DIR` 和 `WEIGHT_DIR` 分别沿用第 4.1 节和第 4.2 节确定的目录。确认输入文件已就绪，输出目录对容器内用户可写。

```bash
DATA_DIR='/data/datasets'
WEIGHT_DIR='/data/weights'
CHECKPOINT_DIR='/data/checkpoints'
LOG_DIR='/data/logs'
```

## 5. 启动镜像

> **开发者填写提示（正式文档需删除本提示）**
>
> 下列命令以 Atlas A2训练系列产品、Atlas A3训练系列产品的设备挂载为例。请按部署规模、NPU 型号和训练场景验证通信方式及设备清单，并在第 5.1～5.3 节填写完整启动命令。启动参数不同的配置应分别列出。
>
> 示例标题直接使用第 1.2 节所列的 NPU 型号，例如“Atlas A2训练系列产品”。同一小节内同一机型有多条命令时，在型号后注明用于区分这些命令的部署规模（第 3.2 节）或训练场景（第 3.3 节），例如“Atlas A2训练系列产品（单机 8 卡，LoRA 微调）”。
>
> - Atlas A2训练系列产品、Atlas A3训练系列产品的案例按实测配置保留 `--device=/dev/devmm_svm` 等管理设备参数。
> - Ascend 950PR&950DT系列产品的案例使用 UB（UnifiedBus）通信时，将 `--device=/dev/devmm_svm` 替换为 `--device=/dev/ummu` 和 `--device=/dev/uburma`，每个参数单独成行。
> - Ascend 950PR&950DT系列产品的案例未使用 UB 时，删除示例中的 `--device=/dev/devmm_svm` 参数。
> - 案例依赖宿主机的 UB 用户态库时，将已验证的库路径和挂载参数写入对应命令。

将 `IMAGE` 设为第 1.2 节拉取的镜像或第 7 章构建的本地镜像，并完成第 4.3 节的挂载路径设置。在第 3.2 节找到所需的部署规模，按表中给出的小节号和示例标题选择适用于本机 NPU 型号及本次训练场景的启动命令。设备编号按本机实际分配情况设置。进入容器后，可执行 `npu-smi info` 查看设备状态，然后按第 6 章启动模型训练。

### 5.1 单机单卡启动指令

**[适用 NPU 型号]**

以下以在单机挂载 0 号 NPU 为例，设备编号按实际分配情况设置。

```bash
docker run -i -t --rm \
  --device=/dev/davinci0 \
  --device=/dev/davinci_manager \
  --device=/dev/devmm_svm \
  --device=/dev/hisi_hdc \
  -v /usr/local/Ascend/driver:/usr/local/Ascend/driver:ro \
  -v /usr/local/dcmi:/usr/local/dcmi:ro \
  -v /usr/local/bin/npu-smi:/usr/local/bin/npu-smi:ro \
  -v /etc/ascend_install.info:/etc/ascend_install.info:ro \
  -v "$DATA_DIR:/data:ro" \
  -v "$WEIGHT_DIR:/weights:ro" \
  -v "$CHECKPOINT_DIR:/checkpoints" \
  -v "$LOG_DIR:/logs" \
  "$IMAGE" \
  bash
```

### 5.2 单机多卡启动

**[适用 NPU 型号]**

以下以在单机挂载 8 个 NPU（设备编号 0～7）为例。若第 3.2 节所选配置的每节点卡数不同，按本机实际分配的设备清单增减 NPU 挂载行。

```bash
docker run -i -t --rm \
  --device=/dev/davinci0 \
  --device=/dev/davinci1 \
  --device=/dev/davinci2 \
  --device=/dev/davinci3 \
  --device=/dev/davinci4 \
  --device=/dev/davinci5 \
  --device=/dev/davinci6 \
  --device=/dev/davinci7 \
  --device=/dev/davinci_manager \
  --device=/dev/devmm_svm \
  --device=/dev/hisi_hdc \
  -v /usr/local/Ascend/driver:/usr/local/Ascend/driver:ro \
  -v /usr/local/dcmi:/usr/local/dcmi:ro \
  -v /usr/local/bin/npu-smi:/usr/local/bin/npu-smi:ro \
  -v /etc/ascend_install.info:/etc/ascend_install.info:ro \
  -v "$DATA_DIR:/data:ro" \
  -v "$WEIGHT_DIR:/weights:ro" \
  -v "$CHECKPOINT_DIR:/checkpoints" \
  -v "$LOG_DIR:/logs" \
  "$IMAGE" \
  bash
```

### 5.3 多机多卡启动

**[适用 NPU 型号]**

以下以 2 个节点、每节点 8 个 NPU 为例。各宿主机均需准备同一镜像，设置 `IMAGE` 及本机挂载路径。将所有节点的 `NNODES` 设为第 3.2 节所选配置的节点数，并按每节点 NPU 卡数和本机分配的设备编号调整挂载清单。主节点的 `NODE_RANK` 为 `0`，其余节点从 `1` 起依次编号，直至 `NNODES - 1`。

在每台主机上，将 `X.X.X.X` 替换为主节点在训练网络上的实际 IP 地址，`MASTER_PORT` 填写主节点为本次作业预留的同一端口。

**在主节点执行**

```bash
MASTER_ADDR='X.X.X.X'
MASTER_PORT=29500
NNODES=2
NODE_RANK=0
```

**在第 2 个节点执行**

```bash
MASTER_ADDR='X.X.X.X'
MASTER_PORT=29500
NNODES=2
NODE_RANK=1
```

各宿主机均在设置上述参数的同一 Bash 会话中执行以下命令启动容器。

```bash
docker run -i -t --rm \
  --network host \
  --device=/dev/davinci0 \
  --device=/dev/davinci1 \
  --device=/dev/davinci2 \
  --device=/dev/davinci3 \
  --device=/dev/davinci4 \
  --device=/dev/davinci5 \
  --device=/dev/davinci6 \
  --device=/dev/davinci7 \
  --device=/dev/davinci_manager \
  --device=/dev/devmm_svm \
  --device=/dev/hisi_hdc \
  -v /usr/local/Ascend/driver:/usr/local/Ascend/driver:ro \
  -v /usr/local/dcmi:/usr/local/dcmi:ro \
  -v /usr/local/bin/npu-smi:/usr/local/bin/npu-smi:ro \
  -v /etc/ascend_install.info:/etc/ascend_install.info:ro \
  -e "NNODES=$NNODES" \
  -e "NODE_RANK=$NODE_RANK" \
  -e "MASTER_ADDR=$MASTER_ADDR" \
  -e "MASTER_PORT=$MASTER_PORT" \
  -v "$DATA_DIR:/data:ro" \
  -v "$WEIGHT_DIR:/weights:ro" \
  -v "$CHECKPOINT_DIR:/checkpoints" \
  -v "$LOG_DIR:/logs" \
  "$IMAGE" \
  bash
```

## 6. 启动模型训练

按第 5 章启动并进入容器后，选择与本次训练场景和部署规模相符的示例，在容器内执行训练命令。

> **开发者填写提示（正式文档需删除本提示）**
>
> 将下方示例标题和命令块中的占位符替换为实际内容。给出已验证、可在容器内直接执行的完整命令，包括进入训练工作目录、初始化所需环境、运行训练脚本或框架启动器并传入必要参数。数据、权重和输出路径应与第 4.3 节的容器内挂载路径一致。
>
> 训练命令因训练场景或部署规模而异时，分别列出命令，并注明对应的第 5 章容器启动示例。多机训练时，注明在哪些节点的容器内执行、是否有启动顺序要求，以及如何使用第 5.3 节传入容器的分布式参数。

**[训练场景与部署规模]**

```bash
[替换为在容器内执行的完整训练启动命令]
```

训练启动后，可在终端查看训练日志。若按第 4.3 节配置了日志输出，也可在对应的宿主机目录查看。

## 7. 基于 Dockerfile 构建镜像

本模型的 Dockerfile 与本指南同目录归档。可在\[待补链接 [模型镜像代码仓库中的构建目录]([Dockerfile代码仓目录URL])\]查看 Dockerfile。构建时按 Dockerfile 中指定的地址和版本获取源码，并安装所需软件包。

### 7.1 镜像构建命令

按目标 NPU 型号和镜像内操作系统选择构建示例，从 Training-Recipes 仓库根目录进入该示例指定的执行目录。`-f` 指定相对于执行目录的 Dockerfile 路径，`-t` 设置本地镜像名称及标签，命令末尾的 `.` 表示将该执行目录作为构建上下文。

**[NPU 型号A] / [发行版及版本A]**　目标标签 `[标签A]`，源码版本 `[源码标签或提交A]`，执行目录 `[相对仓库根目录的执行目录A]`

```bash
docker build -f '[Dockerfile相对路径及文件名A]' [构建选项A] -t '[本地镜像名]:[标签A]' .
```

**[NPU 型号B] / [发行版及版本B]**　目标标签 `[标签B]`，源码版本 `[源码标签或提交B]`，执行目录 `[相对仓库根目录的执行目录B]`

```bash
docker build -f '[Dockerfile相对路径及文件名B]' [构建选项B] -t '[本地镜像名]:[标签B]' .
```

构建完成后，在宿主机设置 `IMAGE`，按第 5 章启动容器，再按第 6 章在容器内启动模型训练。例如，第一项构建产物对应 `IMAGE='[本地镜像名]:[标签A]'`。
