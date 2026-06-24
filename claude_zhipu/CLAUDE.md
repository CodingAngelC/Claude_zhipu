# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个基于 Claude Code 的项目，目前主要包含项目配置文件。项目结构简单，主要关注 Claude Code 的配置和权限管理。

## 开发环境配置

### 权限设置
- 已配置的权限包括：Read、Write、Bash(npm *)、Bash(git *)、Bash(node *)
- 禁止的命令：Bash(rm -rf *)
- 自动压缩功能已启用（80% 阈值）

### 常用命令
- **npm 相关命令**：可以运行 npm 命令进行包管理
- **git 相关命令**：可以运行 git 命令进行版本控制
- **node 相关命令**：可以运行 node 命令执行 JavaScript

## 项目结构

当前项目结构：
```
.
├── .claude/
│   └── settings.local.json  # Claude Code 配置文件
```

## 开发规范

### 代码风格
- 遵循项目现有的代码风格
- 使用项目已采用的命名规范
- 保持代码简洁清晰，避免过度设计

### 提交规范
- 提交信息使用中文
- 遵循项目的 Git 提交规范
- 提交前运行项目的测试命令

### 文档规范
- 代码注释使用中文
- 必要时添加中文说明文档

## 注意事项

- 项目目前较为简单，主要关注配置管理
- 在添加新功能前，请确保了解项目的整体架构
- 遵循 Claude Code 的全局配置规范