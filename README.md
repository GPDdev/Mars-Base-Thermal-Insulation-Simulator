# 火星基地多材料隔热墙优化

<div align="center">
<img alt="Python" src="https://img.shields.io/badge/Python-3-3776AB">
<img alt="Flask" src="https://img.shields.io/badge/Flask-3%2B-222222">
<img alt="Plotly.js" src="https://img.shields.io/badge/charts-Plotly.js-3F4F75">
<a href="LICENSE"><img alt="Apache License 2.0" src="https://img.shields.io/badge/License-Apache--2.0-green"></a>
</div>

[运行方式](#运行方式) / [对比实验](#对比实验) / [材料库](#材料库) / [模型与指标](#模型与指标) / [接口与维护](#接口与维护) / [许可](#许可)

热设计工作室是一个物理课程项目。把混凝土中间的一层换成保温泡沫，室内一侧的温度会怎么变？如果墙里多了一条导热很快的铜带，热量会从哪里流走？程序用二维元胞自动机模拟火星基地隔热墙中的热传导，可以在热力图和温度剖面上对照不同设计。

**Mars-Base-Thermal-Insulation-Simulator** is a cellular automaton simulation of heat transfer through a Mars base wall. Compare material layers, inspect temperature profiles and see how a thermal bridge changes the temperature field.

## 运行方式

在仓库根目录用 Python 3 安装 [依赖](requirements.txt)。要先体验交互界面，可直接启动 Web 版。

```bash
python -m pip install -r requirements.txt
python 启动Web界面.py
```

启动器会打开 <http://localhost:5000/>。页面从 CDN 加载 Plotly.js，查看交互图表需要能访问该资源。仓库保留了从固定场景到交互式设计的三个版本。

| 版本 | 启动命令 | 适用场景 |
| --- | --- | --- |
| 原始版 | `python 热传导.py` | 用 Matplotlib 动画查看固定场景 |
| 桌面版 | `python run_studio.py` | 用 Tkinter 选择材料、设置缺陷、保存设计并生成报告 |
| Web 版 | `python 启动Web界面.py` | 在浏览器里调整参数、播放故事模式和并排比较两组设计 |

桌面版需要 Python 环境提供 Tkinter。Web 版也可用 `python app.py` 进入 Flask 调试模式，仅限本地开发。

## 对比实验

1. 先重置仿真，选择「基础」预设。保持室温目标和火星温度范围不变，启动后记下暂停时的步数、温差和热流密度。
2. 重置后选择「进阶」，在相同步数附近暂停。两次实验的差别是中间一层混凝土换成了保温泡沫。把鼠标移到热力图上读取局部温度，再看下方的中心线温度剖面。
3. 试试「优化」预设，或在最多五个材料栏中自由组合并点击「应用设计」。添加「热桥」或「裂缝」，观察相同材料组合下局部温度场的变化。热桥用铜模拟，裂缝用空气模拟。

「故事模式」依次演示火星环境、纯混凝土、基础保温、多层优化和热桥缺陷五个场景。「对比模式」并排展示含泡沫的墙体和多层墙体。当前前端的 A、B 标题与后端返回顺序相反，核对方案时请以 `app.py` 的 `api_compare_start` 为准，`a` 是多层优化方案，`b` 是混凝土夹泡沫方案。

## 材料库

下表列出 [app.py](app.py) 中 `MaterialLibrary` 的教学模型参数。成本和热扩散系数采用程序中的设定值。

| 材料 | 热扩散系数 α | 热导率 k (W/(m K)) | 密度 (kg/m³) | 成本 |
|------|-------------|------------------|-------------|------|
| 空气 | 0.15 | 0.026 | 1.2 | 0 |
| 混凝土 | 0.008 | 1.4 | 2400 | 100 |
| 保温泡沫 | 0.001 | 0.035 | 50 | 300 |
| 气凝胶 | 0.0003 | 0.015 | 20 | 500 |
| 陶瓷 | 0.002 | 0.8 | 1200 | 200 |
| 金属绝缘 | 0.0005 | 0.005 | 100 | 400 |
| 真空 | 0.0001 | 0.0001 | 0 | 1000 |
| 铜导热层 | 0.12 | 400 | 8960 | 600 |

## 模型与指标

Web 版在 80 × 50 的网格上计算温度。每一步用相邻四格与中心格的温差更新内部温度，采用显式有限差分法近似 `∂T/∂t = α∇²T`。NumPy 负责数组计算，时间步长取 `0.2 dx² / max(α)`。左边界保持室温目标，右边界随火星昼夜周期做正弦变化，上下边界按绝热处理。室内热源位置固定。

| 指标 | Web 版的计算方式 |
| --- | --- |
| 室温、波动 | 室内区域当前各格温度的平均值和标准差。波动表示同一时刻的空间差异 |
| 墙体均温、温差 ΔT | 墙体区域的平均温度，以及内外两侧平均温度之差 |
| 热流密度 q | 先用材料热导率和水平方向温度梯度求热流密度，再对墙体区域取平均 |
| 热阻 R | 温差除以平均热流密度的绝对值，分母加上 `1e-10` 以避免除零 |
| 成本、重量 | 按各材料占用的格数乘以成本或密度后求和，再除以 1000 |

这些量用于相同网格和环境下的方案比较。模型参数和成本、重量的换算经过简化，不能直接用于工程选材。

## 接口与维护

[app.py](app.py) 内置热传导引擎和 Flask 接口。页面布局在 [templates/index.html](templates/index.html)，交互与绘图在 [static/app.js](static/app.js)，样式在 [static/style.css](static/style.css)。桌面版由 [run_studio.py](run_studio.py) 启动 [thermal_design_studio.py](thermal_design_studio.py)。

| 方法和路径 | 用途 |
| --- | --- |
| `GET /api/state` | 读取温度场、材料、剖面和指标 |
| `POST /api/step` | 按 JSON 字段 `n` 推进仿真，默认 5 步 |
| `POST /api/design` | 用 `layers` 数组设置从内到外的材料键名 |
| `POST /api/reset` | 重置温度场和步数并恢复默认多层方案 |

提交模型改动时，请附上使用的材料顺序、温度范围和比较步数，方便其他人复现实验。

## 许可

本项目采用 [Apache License 2.0](LICENSE)。
