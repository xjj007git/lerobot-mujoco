# 🤖 LeRobot Tutorial with MuJoCo

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-orange.svg" alt="License: Apache 2.0"></a>
  <a href="https://github.com/jeongeun980906/lerobot-mujoco-tutorial"><img src="https://img.shields.io/badge/Based%20on-jeongeun980906%2Flerobot--mujoco--tutorial-gree.svg" alt="Based on jeongeun980906/lerobot-mujoco-tutorial"></a>
  <a href="https://github.com/laohao78/lerobot-mujoco"><img src="https://img.shields.io/badge/Based%20on-laohao78%2Flerobot--mujoco-gree.svg" alt="Based on laohao78/lerobot-mujoco"></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10%2B-green.svg" alt="Python 3.10+"></a>
  <a href="https://mujoco.readthedocs.io/"><img src="https://img.shields.io/badge/MuJoCo-3.1.6-red.svg" alt="MuJoCo 3.1.6"></a>
</p>

> “基于开源项目 ***https://github.com/jeongeun980906/lerobot-mujoco-tutorial*** 和 ***https://github.com/laohao78/lerobot-mujoco*** 的复现”

## 复刻部分

### ACT

- `1.collect_data.ipynb`
- `3.train.ipynb`
- `4.deploy.ipynb`

### 改善部分（包括但不限于）

1. 数据收集部分的 `dataset.add_frame` 部分添加的应该是 `{S(t), A(t+1)}`
2. 数据采集部分将 success 判定之后，使得 success 那一帧可以进入数据集
3. 数据收集部分添加补采
4. 数据收集部分添加定点采集
5. 训练部分添加可去除部分不满意数据集
6. 部署部分 ACT 预测动作全部执行，并且部署添加超时重置
7. 键盘操作数据集难免不完善，将开抓（已完成）抬臂（未完成）动作标签提前 10 帧

<img src="./media/act.gif" width="480" height="360" alt="act"></img>

## 🙏 致谢

- 机器人本体资产来自 [robotis_mujoco_menagerie](https://github.com/ROBOTIS-GIT/robotis_mujoco_menagerie/tree/main)
- [MuJoCo parser](./mujoco_env/mujoco_parser.py) 改自 [yet-another-mujoco-tutorial-v3](https://github.com/sjchoi86/yet-another-mujoco-tutorial-v3)
- 训练与数据处理流程参考了 [LeRobot examples](https://github.com/huggingface/lerobot/tree/main/examples)
- plate 与 mug 资产来自 [Objaverse](https://objaverse.allenai.org/)

## 说明

本仓库为个人复现与学习项目，不代表原始项目官方仓库。