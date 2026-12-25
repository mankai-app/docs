---
title: API 参考
description: 开发可与 Mankai 配合使用的 JavaScript 来源插件、Mankai 兼容服务器、编辑扩展、远程图片处理器和自定义 Core ML 模型，以及创建 MMA 书籍归档。
sidebar:
  order: 1
prev: false
---

使用这些 API 和格式规范将你的内容或服务接入 Mankai，或创建 MMA 书籍归档。根据想要构建的内容，选择适合的参考文档。

Mankai 在内部使用插件与来源交互。HTTP 来源需要实现可供 Mankai HTTP 插件调用的兼容服务器 API。JavaScript 来源需要提供 JSON 清单和回调脚本。

如需了解应用的设置和使用方法，请阅读[快速入门](/zh-cn/guides/quick-start/)。

## 选择集成方式

| 开发目标                      | 参考文档                                          | 提供的功能                                                                               |
| :---------------------------- | :------------------------------------------------ | :--------------------------------------------------------------------------------------- |
| 用于 Mankai 的链接和二维码    | [深层链接](/zh-cn/api/deep-links/)                | 用于添加来源、打开漫画详情和配置同步的 URL 格式。                                        |
| JavaScript 来源               | [JavaScript 插件](/zh-cn/api/javascript-plugins/) | 使用 JSON 清单和回调实现浏览、搜索、漫画详情、章节和图片获取。                           |
| Mankai 兼容漫画服务器         | [Mankai 兼容 API](/zh-cn/api/http-api/)           | 通过 Mankai HTTP 插件调用的兼容 HTTP 端点提供浏览、认证、搜索和书库更新检查。            |
| Mankai 兼容来源的编辑功能     | [编辑器 API](/zh-cn/api/editor-api/)              | 通过可选端点扩展 Mankai 兼容 API，管理漫画、章节组、章节、封面和页面图片。               |
| 远程图片处理器或 Core ML 模型 | [图片处理器 API](/zh-cn/api/image-processors/)    | 支持可选 JWT 认证的可配置 HTTP 图片处理服务，以及自定义 Core ML 模型的元数据与打包规范。 |
| 可移植的书籍归档              | [MMA 格式](/zh-cn/api/mma-format/)                | 以 ZIP 归档保存书籍元数据、章节组和页面图片。                                            |

如需在来源或归档中提供多语言内容，请参阅[本地化](/zh-cn/api/localizations/)。

## 模板与实现示例

- [plugin](https://github.com/mankai-app/plugin) 是用于创建 JavaScript 来源插件的模板。
- [server](https://github.com/mankai-app/server) 是用于漫画管理和同步的兼容 HTTP API 实现示例。
