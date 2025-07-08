---
title: 前端监控之 JS Error
date: 2023-11-20 02:31:20
tags: [JavaScript, APM]
---

# 背景

最近在开发公司内 Web APM 平台，记录遇到的相关问题和解决方案。

# Vue JS Error 捕获

Vue.js 内部的 js error 会被 Vue 自身捕获并处理，并不会直接抛出。

可利用 Vue 提供 [app.config.errorHandler](https://vuejs.org/api/application.html#app-config-errorhandler) API 实现异常捕获。

初始化 SDK 时，传入 Vue.js 的 app 实例，并设置 errorHandler 实现 JS Error 的捕获。 

具体实现可参考 sentry-javascript 中关于 Vue.js 的 [errorhandler.ts](https://github.com/getsentry/sentry-javascript/blob/develop/packages/vue/src/errorhandler.ts)。

# 微前端 JS Error 捕获

这里只考虑 [qiankun 微前端框架](https://qiankun.umijs.org/)。

可利用 [添加全局的未捕获异常处理器 API](https://qiankun.umijs.org/zh/api#adderrorhandlerremoveerrorhandler) 实现。
