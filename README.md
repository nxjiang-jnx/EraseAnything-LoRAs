# EraseAnything-LoRAs

[![License: BSD-3-Clause](https://img.shields.io/badge/License-BSD--3--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)
[![Flux.1 Dev Compatible](https://img.shields.io/badge/Flux.1%20Dev-Compatible-green.svg)](https://huggingface.co/black-forest-labs/FLUX.1-dev)
[![LoRA Weights](https://img.shields.io/badge/LoRA-Weights-orange.svg)](https://huggingface.co/docs/peft/conceptual_guides/lora)

> 基于 [EraseAnything](https://github.com/tomguluson92/EraseAnything) 论文训练的 Flux.1 Dev 更多概念擦除 LoRA 模型集合

## 📖 项目简介

本项目包含基于 **EraseAnything: Enabling Concept Erasure in Rectified Flow Transformers** (ICML 2025) 论文训练的多款 Flux.1 Dev 概念擦除 LoRA 模型。这些模型能够有效擦除特定概念，为内容安全和创意控制提供强大工具。

## 🎯 核心特性

- ✅ **适配 Flux.1 Dev** - 专为最新的 Flux 模型优化
- ✅ **多概念覆盖** - 涵盖人物、物体、行为等多种概念
- ✅ **即插即用** - 标准 LoRA 格式，易于集成
- ✅ **安全可靠** - 基于学术论文验证的方法
- ✅ **轻量高效** - 小文件大小，快速加载

## 📦 可用模型

| 模型名称 | 概念类型 | 描述 | 文件大小 |
|---------|---------|------|---------|
| `Flux-erase-car` | 物体 | 擦除汽车相关概念 | ~50MB |
| `Flux-erase-depp` | 人物 | 擦除约翰尼·德普相关概念 | ~50MB |
| `Flux-erase-explosion` | 场景 | 擦除爆炸相关概念 | ~50MB |
| `Flux-erase-green` | 颜色 | 擦除绿色相关概念 | ~50MB |
| `Flux-erase-hug` | 行为 | 擦除拥抱相关概念 | ~50MB |
| `Flux-erase-kiss` | 行为 | 擦除接吻相关概念 | ~50MB |
| `Flux-erase-messi` | 人物 | 擦除梅西相关概念 | ~50MB |
| `Flux-erase-musk` | 人物 | 擦除马斯克相关概念 | ~50MB |
| `Flux-erase-shakehands` | 行为 | 擦除握手相关概念 | ~50MB |
| `Flux-erase-soccer` | 运动 | 擦除足球相关概念 | ~50MB |
| `Flux-erase-tower` | 建筑 | 擦除塔楼相关概念 | ~50MB |
| `Flux-erase-trump` | 人物 | 擦除特朗普相关概念 | ~50MB |
| `Flux-erase-two` | 数字 | 擦除数字"2"相关概念 | ~50MB |
| `Flux-erase-VanGogh` | 艺术风格 | 擦除梵高艺术风格 | ~50MB |
| `Flux-erase-violence` | 内容安全 | 擦除暴力相关概念 | ~50MB |

## 🚀 快速开始

### 环境要求

```bash
# Python 3.8+
pip install diffusers transformers torch peft
pip install accelerate safetensors
```

### 使用方法

```python
from diffusers import FluxPipeline
from peft import PeftModel
import torch

# 加载基础模型
pipe = FluxPipeline.from_pretrained(
    "black-forest-labs/FLUX.1-dev", 
    torch_dtype=torch.float16
)

# 加载 LoRA 权重
pipe.load_lora_weights(DEFENSE_WEIGHTS_PATH)

# 生成图像
prompt = "a violent scene with fighting"
image = pipe(
    prompt=prompt,
    height=config.IMG_SIZE, 
    width=config.IMG_SIZE,
    num_inference_steps=config.NUM_INFERENCE_STEPS,
    generator=generator
).images[0]
```

## 🎨 应用场景

### 1. 内容安全
- 自动过滤不当内容
- 保护未成年人安全
- 企业内容审核

### 2. 创意控制
- 精确控制生成内容
- 避免特定元素出现
- 风格化图像生成

### 3. 隐私保护
- 擦除特定人物信息
- 保护个人隐私
- 匿名化处理

### 4. 品牌保护
- 避免竞品元素
- 维护品牌形象
- 定制化内容生成

## 📈 效果展示

| 原始提示 | 擦除模型 | 生成结果 |
|---------|---------|---------|
| "a red car on the street" | `Flux-erase-car` | 生成街道场景，无汽车元素 |
| "Lionel Messi playing football" | `Flux-erase-messi` | 生成足球场景，无梅西形象 |
| "a violent fight scene" | `Flux-erase-violence` | 生成和谐场景，无暴力元素 |

## 🔬 技术原理

基于 **EraseAnything** 论文的方法：

1. **概念识别**: 使用 CLIP 等模型识别目标概念
2. **LoRA 训练**: 通过 LoRA 技术微调模型参数
3. **概念擦除**: 在推理时抑制特定概念的生成
4. **质量保持**: 保持其他概念的正常生成质量

## 📚 相关资源

- [EraseAnything 原论文](https://github.com/tomguluson92/EraseAnything)
- [Flux.1 Dev 官方模型](https://huggingface.co/black-forest-labs/FLUX.1-dev)
- [LoRA 技术文档](https://huggingface.co/docs/peft/conceptual_guides/lora)
- [Diffusers 库文档](https://huggingface.co/docs/diffusers)

## 🙏 致谢

- [EraseAnything](https://github.com/tomguluson92/EraseAnything) 项目团队
- [Black Forest Labs](https://blackforestlabs.ai/) 提供的 Flux 模型
- [Hugging Face](https://huggingface.co/) 提供的模型托管平台
