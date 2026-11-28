# Training-Recipes

Training-Recipes 收录昇腾 NPU 上的模型训练实践。当前，`preview/` 收录模型专属训练预览镜像的构建源文件和使用与构建指南。

## 模型预览

在 [`preview/`](preview/) 下，按 Hugging Face 权重仓 `发布方/模型名` 中的 `模型名` 查找对应目录，例如 `DeepSeek-V4.1-Flash`。镜像构建Dockerfile、模型指南随预览镜像发布加入，并在本节提供直达链接。各模型指南包含镜像获取方式、适用硬件和操作系统、启动与构建命令。

## 参与贡献

- [训练预览镜像使用与构建指南模板](preview/template/README.template.md)
- [训练预览镜像 Dockerfile 模板](preview/template/Dockerfile)

新增模型前，先用 Hugging Face 权重仓 `发布方/模型名` 中的 `模型名` 在 `preview/` 下查找已有目录。需要新建目录时，沿用该模型名的大小写和标点，例如 `preview/DeepSeek-V4.1-Flash/`。

将 `preview/template/README.template.md` 复制到模型目录，填写模型的实际镜像信息后，将副本重命名为 `README.md`。用于构建发布镜像的 Dockerfile 和所需构建文件一并归档到该目录。

## 预览声明

本仓 `preview/` 下的模型训练镜像仅供预览体验。使用者应遵守镜像及开源模型的许可条款。镜像提供方对商业使用不作任何承诺，商业使用风险由使用者自行承担。
