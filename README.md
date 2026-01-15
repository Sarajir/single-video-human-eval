# 单视频推理正确性评判指南

本仓库包含单视频推理正确性评判的完整指南文档。

## 📄 文档

- **[单视频评判指南_Reasoning_Correctness.md](./单视频评判指南_Reasoning_Correctness.md)** - 完整的评判指南

## 📋 文档用途

用于对单个生成的视频进行推理正确性评分（1-5分）

## 🎯 评测维度

**Reasoning Correctness（推理正确性）**

## 📊 评分范围

1分（完全错误）到 5分（完全正确）

## 🔍 评测重点

- **任务定义的符合性**（Task Definition Compliance）：视频是否按照任务提示的要求执行
- **推理逻辑的正确性**（Reasoning Correctness）：视频中的操作序列是否逻辑连贯、推理步骤是否正确
- **人类视角的合理性**（Human Acceptability）：解决方案是否在人类看来是合理的、符合常识和预期

## 📚 适用任务

本评测适用于所有基于 [vm-dataset](https://github.com/vm-dataset) 的推理任务，包括但不限于：

- 序列推理任务（如按顺序连接、按规则排列）
- 计数和识别任务（如数对象、识别模式）
- 路径规划任务（如找路径、导航）
- 物理推理任务（如重力、碰撞、运动）
- 符号编辑任务（如插入、删除、替换）
- 构造和组装任务（如堆叠、排列、组合）
- 逻辑推理任务（如逻辑门、条件判断）
- 其他需要推理的视频生成任务

## 📖 快速开始

1. 阅读 [单视频评判指南_Reasoning_Correctness.md](./单视频评判指南_Reasoning_Correctness.md)
2. 理解评分标准（1-5分）
3. 按照评判流程进行评分

## 🔗 相关资源

- 双视频比较指南：https://github.com/Sarajir/-side-by-side-human-eval
- vm-dataset：https://github.com/vm-dataset

## 📝 文档版本

- **版本**：v2.1
- **最后更新**：2025-01-15

