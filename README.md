# 紫微求解器

紫微求解器提供稀疏直接法和 Krylov 子空间迭代法，用于求解大型稀疏线性方程组。Windows x64 SDK 支持双精度实数与复数矩阵，提供 C++ 接口、运行库和调用示例。

## 下载

在[本仓库的发布页](https://github.com/plumUESTC/ZiweiSolver/releases/latest)展开 **Assets**，即可下载下列文件。每个发行包的 SHA-256 校验值见对应版本的发布说明。

| 文件 | 用途 |
|---|---|
| `ZiweiSDK-Windows-x64.zip` | SDK 主包。开发 C++ 客户端或运行示例时下载，解压后阅读 `ZiweiSDK/README.md`。 |
| `ZiweiSDK-Sources-Relink.zip` | 对应的第三方源码和重新链接材料。需要修改相应库时，与主包解压到同一父目录，然后按 `ZiweiSDK/relink/README.md` 操作。 |

2026-11-26 发布的两个 ZIP 也可从原发布仓库下载。[原仓库首页](https://github.com/meijunchen740-alt/Ziwei-Solver) · [原版本下载页](https://github.com/meijunchen740-alt/Ziwei-Solver/releases/tag/2026-11-26)
