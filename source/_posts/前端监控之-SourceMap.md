---
title: 前端监控之 SourceMap
date: 2024-05-05 02:30:48
tags: [JavaScript, SourceMap, APM]
---

# SourceMap CI/CD 流程中自动上传

在应用 CI/CD 流程中增加一个 Stage ，在完成 build 之后，部署应用之前执行。

使用 @apm-insight-web/upload-sourcemaps 包将 sourcemap 上传，由于是私有化部署，需要设置正确的 host 参数。

# 微前端 SourceMap 特殊处理

由于微前端独特的 JS 沙箱机制，在实际运行时会对原本的应用代码做修改。导致基于原本代码生成的 sourcemap 和实际运行代码不匹配。（典型场景为出现 JS Error 时代码行号不一致）。

具体原因参考 [import-html-entry](https://github.com/kuitos/import-html-entry/blob/master/src/index.js) 的 `getExecutableScript` 方法实现，会在原本代码前加上部分特定代码。

```javascript
function getExecutableScript(scriptSrc, scriptText, opts = {}) {
	// ...
	return strictGlobal
		? (
			scopedGlobalVariableDefinition
				? `;(function(){with(this){${scopedGlobalVariableDefinition}${scriptText}\n${sourceUrl}}}).bind(window.proxy)();`
				: `;(function(window, self, globalThis){with(window){;${scriptText}\n${sourceUrl}}}).bind(window.proxy)(window.proxy, window.proxy, window.proxy);`
		)
		: `;(function(window, self, globalThis){;${scriptText}\n${sourceUrl}}).bind(window.proxy)(window.proxy, window.proxy, window.proxy);`;
}
```

当前解决方案为需添加的特定代码和原本代码之间添加一个换行符。同时在生成 sourcemap 时在原本代码顶部添加一个空行。以此保证代码行数和在微前端容器中实际运行时一致。

使用 sentry 也可参考该 [issue](https://github.com/umijs/qiankun/issues/1088#issuecomment-1021894711) 中的解决方案。
