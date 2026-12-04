# STK 与 MATLAB 轨道及星座仿真

[English](README.md)

**技术栈** · STK, MATLAB, COM automation

## 项目简介

使用 STK 场景和 MATLAB 自动化接口完成轨道课程实验。

## 系统架构

```mermaid
flowchart LR
    A["Orbit and scenario inputs"]
    B["MATLAB COM automation"]
    C["STK analysis"]
    D["Coverage and maneuver outputs"]
    A --> B --> C --> D
```


## 数学模型

$$
v=\sqrt{\mu(2/r-1/a)}
$$

## 算法与实现

以轨道要素和场景几何为输入，通过 MATLAB 调用 STK 完成网格重访、Walker 覆盖和机动场景。

## 实验或仿真结果

历史仿真报告涵盖覆盖、链路、姿态、摄动与轨道转移。结论依赖场景设置。



## 仓库结构

公开版本提供双语技术说明和架构图。下方运行说明对应历史工程环境与入口。

## 环境与用法

需要 MATLAB 以及与 COM ProgID 匹配的 STK 授权环境。连接 STK 前检查 Exp15 系列脚本与 Exp16.m。

## 证据来源与署名

Exp15_MaxRevisit_Grid.m、Exp15_Walker_Coverage.m、Exp16.m 与历史场景报告。

课程报告含合作者信息及第三方讲义。发布前核实署名并逐个检查场景。

原始资产的再分发须获得相应权利人的许可。
