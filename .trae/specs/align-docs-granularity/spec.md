# 文档颗粒度对齐优化 Spec

## Why
项目总览、技术栈清单、全景图与实际学习文档之间存在颗粒度不一致的问题，导致信息不同步、维护困难。

## What Changes
- 更新00-技术树全景图.md中01-AI基础技术、04-AI多媒体、09-项目管理等方向的详细内容表，使其与实际学习文档一致
- 更新项目计划总览.md中6.1文档结构，补充方向02-10和附录的完整文件列表
- 更新全景图2.2技术分类总览表中缺失的技术条目
- 更新全景图版本号和更新时间

## Impact
- Affected specs: 项目计划总览.md、00-技术树全景图.md
- Affected code: 无代码影响，纯文档更新

## ADDED Requirements

### Requirement: 全景图与实际文档对齐
全景图各方向的"核心内容"表 SHALL 与对应方向的实际学习文档完全一致。

#### Scenario: 01-AI基础技术对齐
- **WHEN** 查看00-技术树全景图.md中3.1节01-AI基础技术核心内容表
- **THEN** 应包含所有35个学习文档的条目，包括新增的：大语言模型提示词详解、数据规范提示词详解、图片提示词详解、提示词工具详解、Vibe Coding概念详解、CodeBuddy详解、Function Call详解、Structured Output详解、A2A协议基础、VSCode开发环境、vLLM生产级推理、llama.cpp高效推理、LM Studio桌面应用、Text-Generation-WebUI、Cherry Studio使用

#### Scenario: 04-AI多媒体对齐
- **WHEN** 查看00-技术树全景图.md中3.4节04-AI多媒体核心内容表
- **THEN** 应包含AI音乐生成的7个文档条目（Suno、Udio、Stable Audio、MusicGen、AudioCraft、ACE-Step、Riffusion），以及Stable Diffusion WebUI详解

#### Scenario: 09-项目管理对齐
- **WHEN** 查看00-技术树全景图.md中3.9节09-项目管理核心内容表
- **THEN** 应与实际6个学习文档一致（Git版本控制、分支管理策略、代码审查规范、团队协作工具、CI-CD基础、项目管理工具），而非当前的"项目规划/进度管理/风险管理"等不存在的内容

#### Scenario: 2.2技术分类总览表对齐
- **WHEN** 查看全景图2.2技术分类总览表
- **THEN** 应包含所有实际存在的技术条目，包括新增的提示词特化文档、AI音乐生成7个项目、CodeBuddy、Trae、Function Call、Structured Output、A2A协议等

### Requirement: 项目总览文档结构完整
项目计划总览6.1节 SHALL 列出所有方向02-10和附录的完整文件清单。

#### Scenario: 方向02-10文件列表完整
- **WHEN** 查看项目计划总览6.1节
- **THEN** 方向02-10的每个子目录下都列出完整的.md文件列表

#### Scenario: 附录文件列表完整
- **WHEN** 查看项目计划总览6.1节
- **THEN** 附录列出5个具体文件名而非"(5个文件)"

## MODIFIED Requirements

### Requirement: 全景图版本更新
全景图版本号从v1.3更新为v1.4，更新时间更新为2026-05-03。

## REMOVED Requirements
无
