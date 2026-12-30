# 外汇 Forex
汇率换算 + 走势（近30/90天）。货币：CNY HKD USD EUR GBP JPY SGD AUD KRW。
数据源：Frankfurter 免费 API（api.frankfurter.dev/v1，欧洲央行参考汇率，工作日更新，无需 Key）。
离线时显示 localStorage 缓存并标注日期。WebView 单文件 app.html，GitHub Actions 打包 APK（push master 出 Artifact，打 v* tag 发 Release）。
