# HCI 常用量表中文版（LaTeX）

本仓库收录了人机交互（HCI）研究中常用量表的**中文翻译版本**，使用 LaTeX 排版，可直接编译为 PDF 用于用户实验。

## 包含量表

| 文件 | 量表 | 说明 |
|------|------|------|
| `sus.tex` | 系统可用性量表（SUS） | 10 题，5 点 Likert 量表，评估系统整体可用性 |
| `nasatlx.tex` | NASA-TLX 量表 | 6 个维度，评估任务认知负荷 |
| `ipq.tex` | Igroup 临场感问卷（IPQ） | 14 题，7 点量表，评估虚拟环境临场感 |

## 使用方法

需要安装支持中文的 LaTeX 发行版（如 TeX Live / MacTeX），使用 `xelatex` 编译：

```bash
xelatex sus.tex
xelatex nasatlx.tex
xelatex ipq.tex
```

## 原始英文版

如需原始英文版量表，推荐前往 [CopyQues](https://github.com/Davin-Yu/CopyQues) 获取。
