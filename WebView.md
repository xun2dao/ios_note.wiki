# WebView
ios中可以加载网页视图，ios2.0～当前，提供了UIWebView，UIWebView稳定性不好，crash会直接导致app崩溃，且对最新的html和css支持性不够好。另一个解决这方面问题的控件是WebKit中的WKWebView，它是一个独立的进程，crash后不会导致app崩溃，且对最新的html和css支持比较好。

## 常用接口
WKWebView常用接口主要有两个：
1. loadRequest


## 控制WKWebView的加载过程
我们可以通过WKNaviationDelegate，控制WebView的加载过程：
1. PolicyNavigation : 是否允许加载网页内容
2. didFinishNavigation: 结束加载
3. didFailedNavigation: 加载失败，可以在这个函数中做些加载失败的后续操作

## KVO添加加载进度条
WKWebView中有个estimatedProgress属性，表示网页加载进度，我们可以通过KVO（KeyValueObserving)的方式，监听这个值.
```objective-c
[self.webView addObserver:self keyPath:@"estimatedProgress" options:NSKVOOptionsNew context:nil];
```

ios中的web应用是基于ios自带的JSCore实现交互的，基于JSCore，实现了js调用native或者native调用js的方式。继而发展出跨平台和热修复等技术。

<img width="327" alt="image" src="https://github.com/user-attachments/assets/390a2cd9-6027-45d9-82d6-d604d906b448">
