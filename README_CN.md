# STK 与 MATLAB 轨道及星座仿真

[English](README.md)

使用 STK 场景和 MATLAB 自动化接口完成轨道课程实验。

**技术栈** · STK, MATLAB, COM automation

## 系统架构

```mermaid
flowchart LR
    A["Orbit and scenario inputs"]
    B["MATLAB COM automation"]
    C["STK analysis"]
    D["Coverage and maneuver outputs"]
    A --> B --> C --> D
```

## 覆盖重访与变轨情景

MATLAB 脚本通过 STK 自动化处理网格重访、Walker 星座覆盖和变轨示例。重访统计依赖分析窗口、网格分辨率及访问约束。变轨示例须在同一位置、同一单位制下计算速度差。

$$
v_1=\sqrt{\mu/r_1},\quad v_{t,1}=\sqrt{\mu(2/r_1-1/a_t)},\quad a_t=(r_1+r_2)/2
$$

## 历史结果与验证边界

历史结果属于场景仿真。复现依赖 STK 设置、传播器和访问规则，本轮未重跑 STK。

## 运行方式

本页提供公开技术说明。实际运行依赖相应项目的完整输入、软件环境及授权。

## 证据与来源

来源：历史覆盖和变轨课程报告及 STK、MATLAB 脚本。
