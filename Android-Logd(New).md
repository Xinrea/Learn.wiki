`简介`：`Android Logger`驱动模块已经在`Android 5.0 (Lollipop)`中被移除，取而代之的是`logd`，其功能采用`Unix Socket`来实现

`位置`：`platform/system/core/logd`

首先，还是从最基本的类开始看起

## Class LogBufferElement
