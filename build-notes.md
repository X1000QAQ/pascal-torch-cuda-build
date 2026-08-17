# PyTorch 2.9.1 (sm_61) 自编译复现步骤

P4 (GP104, sm_61) 上从源码编译带 cuDNN 8.9 的 torch 2.9.1。全程约 3 小时（ninja -j4）。

## 0. 前置

```bash
sudo apt install python3-dev build-essential cmake ninja-build git
# CUDA 12.9 host 环境（Pascal 最高支持到 12.x 系）
# cuDNN 8.9.7 wheel 手动下载解压（704MB），放到 /usr/local/cuda-12.9
```

## 1. 源码

```bash
git clone --depth 1 --branch v2.9.1 https://ghfast.top/https://github.com/pytorch/pytorch.git
cd pytorch
git submodule sync && git submodule update --init --recursive
```

**坑**：ghfast.top 会 403 限流，短暂失败等恢复或换直连。
submodule 浅克隆不完整（目录空只有 .git）→ 逐个 `rm -rf` 后重拉。
fbgemm/external/asmjit 是嵌套 submodule，git 不认顶层路径 → 手动 clone 并按 fbgemm gitlink 的 commit 精确 checkout（新版 asmjit 是 snake_case API，fbgemm 要 camelCase）。

## 2. 编译配置

```bash
export TORCH_CUDA_ARCH_LIST="6.1"
export USE_CUDNN=1 USE_NCCL=0 USE_DISTRIBUTED=0 USE_MKLDNN=0 USE_KINETO=0
# kineto 的 dynolog 子模块缺失 → USE_KINETO=0 跳过

python setup.py bdist_wheel
# 或 cmake + ninja：
cmake -DUSE_NUMPY=ON \
      -DPython3_NumPy_INCLUDE_DIR=<venv>/lib/python3.12/site-packages/numpy/_core/include \
      -DPython_NumPy_INCLUDE_DIR=<venv>/lib/python3.12/site-packages/numpy/_core/include \
      ..
ninja -j4
```

**坑（重要）**：
- **NumPy 必须显式指定 include 路径**！numpy 2.5.x 的 include 移到 `numpy/_core/include`（新布局），CMake FindPython3 只找旧路径 `numpy/core/include` → NOTFOUND → `USE_NUMPY=OFF` → 编译出的 torch 报 `PyTorch was compiled without NumPy support`（tensor.numpy() 直接炸，ComfyUI 保存图片必挂）
- 内存：19G RAM + 16G swap 都紧张，`MAX_JOBS=4` 稳
- `.ninja_log` 版本被重置时 ninja 会全量重编（7253 目标），属正常现象，别慌

## 3. 安装

```bash
pip install --no-deps --force-reinstall torch-2.9.1a0+gitd38164a-cp312-cp312-linux_x86_64.whl
```

## 4. 验证（必做）

```bash
python -c "import torch; a=torch.ones(3); print(a.numpy())"   # NumPy 支持
python -c "import torch; x=torch.randn(16,16,device='cuda'); print(torch.nn.functional.conv2d(x[None,None],x[None,None]).shape)"  # cuDNN 卷积
```

## 5. 配套：P4 跑最新 ComfyUI

- ComfyUI master (v0.33.0+) + 本 wheel → 直接可用
- MultiGPU 插件 pollockjj/ComfyUI-MultiGPU 正常（44 节点）
- ComfyUI v0.15.0+ 自带 `comfy/memory_management.py`，旧版 shim 可删
- **不要装 comfy-kitchen**：torch 2.3.1/2.9.1 都无 `torch.library.custom_op`（新 API），import 即炸

## 参考

- 上游讨论：Comfy-Org/ComfyUI issue #10468（torch 2.7+ 砍 Pascal）
- 分水岭：cuDNN 8.x 有 sm_60 cubin（兼容 sm_61）✅；cuDNN 9.x 只有 sm_75+ ❌
