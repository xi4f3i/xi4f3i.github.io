---
title: 前端监控之 HTTP 请求
date: 2024-01-07 01:53:39
tags: [JavaScript, HTTP, APM]
---

# 获取自定义 Response Header

后端服务通常会为每次请求生成一个 ID ，并在 Response Header 中设置一个自定义的 Header （如：X-Request-ID）返回。

默认情况下，JavaScript 只能访问[列入 CORS 白名单的响应标头](https://developer.mozilla.org/zh-CN/docs/Glossary/CORS-safelisted_response_header)。

可以通过设置 [Access-Control-Expose-Headers](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Access-Control-Expose-Headers) 响应标头，用于扩展 CORS 白名单。

# 访问资源耗时和服务器指标

JavaScript 中可通过 [Resource Timing API](https://developer.mozilla.org/zh-CN/docs/Web/API/Performance_API/Resource_timing) 获取资源加载的网络计时数据。

通过 Response Header 中的 [Server-Timing](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Server-Timing) 或 [PerformanceServerTiming](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceServerTiming) 获取后端服务器指标。

但是他们都会受到跨源限制。

可以通过设置 [Timing-Allow-Origin](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Timing-Allow-Origin) 响应标头以允许 JavaScript 访问相关 API 和数据。
