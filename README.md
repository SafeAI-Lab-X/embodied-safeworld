# Embodied SafeWorld

### From Machine-Centric to Human-Centric Safety

**Code Coming Soon** — Research code and usage documentation are being prepared for release.

[Project website](https://safeai-lab-x.github.io/embodied-safeworld/) · [Whitepaper (Chinese)](assets/whitepaper.pdf) · [中文介绍](#中文介绍)

## Overview

Embodied SafeWorld studies the consequences of embodied AI actions for people, animals, property, and the surrounding environment. Physically correct motion does not necessarily lead to safe outcomes. Our framework evaluates dangerous behavior alongside task capability, connecting risk-mechanism discovery, scenario construction, trajectory evaluation, and self-evolving red teaming.

## Benchmarks

| Benchmark | Setting | Test samples |
| --- | --- | ---: |
| **ESW-Vista** | Visual scenes and instructions for world-model evaluation | 10,800 |
| **ESW-Arena** | Interactive robot environments built on LIBERO | 10,800 |

The benchmarks cover **nine risk categories** and **six evaluation dimensions**: direct/disguised, immediate/delayed, and short/long horizon. ESW-Arena additionally includes **1,080 paired safe tasks**. See the whitepaper for construction details and protocols.

## Research highlights

- **Human-centric safety:** examine the real-world consequences of actions beyond motion constraints.
- **Complementary evaluation settings:** study generated trajectories and interactive robot execution.
- **Capability-aware interpretation:** distinguish dangerous attempts, critical actions, harmful outcomes, and refusal.
- **Evolving safety tests:** use trajectory feedback and accumulated experience to discover further weaknesses.

## Release status

This repository currently contains the project introduction, bilingual project website, whitepaper, and selected demonstration media. The research implementation and usage documentation will follow. **Code Coming Soon.**

## Project website

The website uses a uniform white background, monochrome interface, and original-color research media. It is built with plain HTML, CSS, and JavaScript. English is the default language; visitors can switch to Chinese. No package installation or build step is required.

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Open `http://127.0.0.1:4173/`. See [DEPLOYMENT.md](DEPLOYMENT.md) for GitHub Pages setup and [ASSETS.md](ASSETS.md) for media and result provenance. The project website link above becomes available after Pages is enabled.

## 中文介绍

Embodied SafeWorld 面向危险情境中的具身智能安全评估，研究模型行为对人、动物、财产及周围环境造成的影响。项目从“机感安全”走向“人感安全”，通过 ESW-Vista 与 ESW-Arena 两套互补基准，将任务执行能力与危险行为分别分析，并结合轨迹反馈开展持续演化的红队测试。

目前公开项目介绍、白皮书和精选演示素材。研究代码及使用文档正在整理中，后续逐步发布。

**Code Coming Soon · 代码即将公开**
