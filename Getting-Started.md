[English](Getting-Started-en) | [简体中文](Getting-Started)

# 快速开始

目标：在自己的 NeoForge 模组中注册一个 JIV 插件，显示一条“圆石 → 石头”的演示配方，并添加工作站入口和物品说明。

本例只演示 **JIV 的显示与查询**。它不会注册 Minecraft 配方、增加机器或改变游戏中的合成规则。实际接入时，应把示例数据替换为你自己的客户端配方数据。

## 1. 添加开发依赖

JIV **0.0.1-alpha-7** 已发布到 [Eaker Maven](https://maven.eaker.xyz/releases)。Maven 坐标为：

```text
io.github.eakerzt:jiv-26.1.2-neoforge:0.0.1-alpha-7
