# CESM LENS on AWS 教程

<img src="notebooks/images/logos/NSF-NCAR_Lockup-UCAR-Dark_102523.svg" alt="NCAR logo" width="700"/>

[![nightly-build](https://github.com/ProjectPythia/cesm-lens-aws-cookbook/actions/workflows/nightly-build.yaml/badge.svg)](https://github.com/ProjectPythia/cesm-lens-aws-cookbook/actions/workflows/nightly-build.yaml)
[![Binder](https://binder.projectpythia.org/badge_logo.svg)](https://binder.projectpythia.org/v2/gh/ProjectPythia/cesm-lens-aws-cookbook/main?labpath=notebooks)
[![DOI](https://zenodo.org/badge/509240024.svg)](https://zenodo.org/badge/latestdoi/509240024)

> **译者的话**
>
> 本仓库是 [Project Pythia / cesm-lens-aws-cookbook](https://github.com/ProjectPythia/cesm-lens-aws-cookbook) 的中文翻译版。原项目由 [Pythia](https://projectpythia.org/) 社区维护，是一套面向气候与地球科学领域的 Python 实战教程。
>
> 翻译的目标是让国内的气候、大气、海洋领域的同学和研究者能够更方便地学习和使用 CESM LENS 等开源数据集。教程中涉及的技术术语尽量保留英文原文，以方便与原始文档和代码对照。代码部分保持不变，仅对 Markdown 文本和注释进行了翻译。
>
> 本翻译基于 LLM 自动翻译 + 人工校对完成，如有不当之处欢迎提 Issue 或 PR。
>
> —— [longtsing](https://github.com/longtsing)

---

## 关于本教程

本教程介绍如何使用 Xarray 和 Dask 分析公开托管在 Amazon S3（us-west-2 区域）上的 CESM LENS 数据，是 Project Pythia Cookbook 系列的一部分。

### 学习动机

[美国国家大气研究中心（NCAR）](https://ncar.ucar.edu/)社区地球系统模型大集合（[CESM LENS](https://www.cesm.ucar.edu/community-projects/lens)）数据集包含 1920–2100 年期间的 40 个成员气候模拟集合。所有模型运行均遵循相同的辐射强迫情景：2005 年之前为历史情景，之后为 RCP8.5。RCP8.5（代表浓度路径 8.5）指的是[政府间气候变化专门委员会第五次评估报告（IPCC AR5）](https://www.ipcc.ch/report/ar5/wg1/)中考虑的最坏情况情景。40 次运行中的每一次都从略有不同的初始大气状态开始（通过以舍入误差级别随机扰动温度创建）。数据包含大气、海洋、陆地和冰域中的表面（2D）和体积（3D）变量。

LENS 数据总量约为 500 TB，传统上可通过 NCAR 气候数据网关（[CDG](https://www.earthsystemgrid.org/dataset/ucar.cgd.ccsm4.CESM_CAM5_BGC_LE.html)）下载或通过 Web 服务访问。目前，包含最常用变量的子集（压缩后约 70 TB）已得益于 [AWS Public Dataset Program](https://aws.amazon.com/opendata/open-data-sponsorship-program/)，在 [AWS S3](https://registry.opendata.aws/ncar-cesm-lens/) 上免费提供。

## 原作者

[查看 `NCAR/cesm-lens-aws` 仓库的贡献者](https://github.com/NCAR/cesm-lens-aws/graphs/contributors)

### 贡献者

<a href="https://github.com/ProjectPythia/cesm-lens-aws-cookbook/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ProjectPythia/cesm-lens-aws-cookbook" />
</a>

## 教程结构

### 基础知识

本节包含一个 Notebook，介绍如何使用 Intake-ESM 从 AWS 访问 CESM LENS 数据，包括增强型目录（enhanced catalog）的使用示例。

### 实战案例

本节包含一个使用本数据集复现 BAMS 已发表论文中两张图的示例。

## 如何运行

### 方式一：在线运行（推荐新手）

最简单的方式是通过 Binder 直接在浏览器中运行，无需安装任何软件：

1. 打开你感兴趣的 Notebook 页面
2. 点击页面右上角的 🚀 火箭图标
3. 选择 **"launch Binder"**
4. 等待环境加载完成后即可交互

> 如果你不熟悉 Jupyter Notebook 的操作，可以参考 [Jupyter 入门指南](https://foundations.projectpythia.org/foundations/getting-started-jupyter)。

### 方式二：本地运行

如果你想在本地机器上运行，请按以下步骤操作：

1. 克隆仓库

   ```bash
   git clone https://github.com/ProjectPythia/cesm-lens-aws-cookbook.git
   cd cesm-lens-aws-cookbook
   ```

2. 创建并激活 conda 环境

   ```bash
   conda env create -f environment.yml
   conda activate cla-cookbook-dev
   ```

3. 启动 JupyterLab

   ```bash
   cd notebooks/
   jupyter lab
   ```

首次运行建议先浏览 [Pythia Foundations](https://foundations.projectpythia.org) 中的 Python 和 Jupyter 基础内容。
