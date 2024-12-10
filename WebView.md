# WebView
ios中可以加载网页视图，ios2.0～当前，提供了UIWebView，UIWebView稳定性不好，crash会直接导致app崩溃，且对最新的html和css支持性不够好。另一个解决这方面问题的控件是WebKit中的WKWebView，它是一个独立的进程，crash后不会导致app崩溃，且对最新的html和css支持比较好。

## 常用接口
WKWebView常用接口主要有两个：
1. loadRequest


## 控制WKWebView的加载过程
我们可以通过WKNaviationDelegate，控制WebView的加载过程：
