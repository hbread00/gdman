# AGENTS.md

本项目为 Godot 项目和引擎管理工具，由 Godot 编写

| 目录 | 介绍 |
| - | - |
| ./src | 项目源码部分 |
| ./asset | 非代码资产 |
| ./src/global | 全局单例 |
| ./src/global/manifest | 各版本引擎下载地址清单 |
| ./src/page | 各页面的独立目录 |
| ./src/page/project | 项目管理页面 |
| ./src/page/engine | 引擎版本管理页面 |
| ./src/page/download | 下载管理页面 |
| ./src/page/setting | 设置页面 |

下载地址清单同时负责

- 工具正式发版时，作为内置清单
- 工具未发版但引擎有新版本时，更新推送到开源仓库后作为远端清单
