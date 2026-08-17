# pascal-torch-cuda-build

PyTorch 2.9.1 自编译 wheel，专为 **NVIDIA Pascal 架构（sm_60/sm_61）** 打造，带 **cuDNN 8.9 加速**。

P4 (GP104, sm_61) 实测通过：矩阵乘 ✅ 卷积 ✅ NumPy ✅，跑最新 ComfyUI 出图正常。

## 为什么需要这个

- 官方 wheel：torch 2.3.1+cu121 是支持 Pascal 的**最后版本**（2.4+ 配套 cuDNN 9.x 砍掉 sm_60/61 → 卷积直接挂）
- torch 2.7.1+ 连 `compute_60` PTX 兜底都移除（arch 列表 sm_75+）
- 社区自编译方案（如 homarone00/torch-pascal-builds）通常**禁用了 cuDNN** → 卷积慢 4.4x（2.2ms vs 0.5ms）
- 本 wheel：自编译时链接 **cuDNN 8.9.7**，卷积性能接近官方 2.3.1 水平

## 内容

| 文件 | 说明 |
|---|---|
| `torch-2.9.1a0+gitd38164a-cp312-cp312-linux_x86_64.whl` | 242MB wheel，Python 3.12，x86_64，CUDA 12.9，cuDNN 8.9.7，arch=['sm_61'] |
| `build-notes.md` | 完整编译复现步骤（含踩坑记录） |

## 实测结果（Tesla P4 ×2, sm_61）

```
torch: 2.9.1a0+gitd38164a
cuda: 12.9
cudnn: 8907
arch: ['sm_61']
matmul ✅  numpy ✅  conv2d ✅
ComfyUI v0.33.0: 出图正常（星空/人像测试图通过）
```

## 安装

```bash
# 备份旧 torch 后装进你的 venv（--no-deps 不动其他依赖）
pip install --no-deps --force-reinstall torch-2.9.1a0+gitd38164a-cp312-cp312-linux_x86_64.whl

# 验证
python -c "import torch; print(torch.__version__, torch.version.cuda, torch.backends.cudnn.version(), torch.cuda.get_arch_list())"
```

## 环境

- 编译机：Ubuntu 24.04, Python 3.12, CUDA 12.9 (host), cuDNN 8.9.7 (自备 wheel 解压)
- 编译配置：`TORCH_CUDA_ARCH_LIST="6.1" USE_CUDNN=1 USE_NCCL=0 USE_DISTRIBUTED=0 USE_MKLDNN=0 USE_KINETO=0 USE_NUMPY=ON`
- 构建目录：ninja -j4，全程 ~3 小时（32GB RAM 会吃紧，建议 8GB+ swap）

## 已知限制

- 只编了 sm_61（P4 及同代）。需要其他 Pascal 卡（如 P100 sm_60）请自行加 arch 重编
- 单卡/双卡均可用（P4 双卡实测 OK）
- 未启用 NCCL/Distributed（本地推理用不上）

## License

PyTorch BSD-3。NVIDIA cuDNN 组件受 NVIDIA EULA 约束，**分发风险自负**——本 wheel 仅用于个人 Pascal 卡救急。
