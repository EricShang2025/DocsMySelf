> [屏幕瞬时缩放的一个冲击效果](#屏幕瞬时缩放的一个冲击效果)

### 屏幕瞬时缩放的一个冲击效果
*适用于bingo换卡、slot-spin-end|bigwin等想要有冲击表现力的场景*

以相机为例：
```
let main_camera = CameraCtrl.Instance.getMainCamera();
tween(main_camera)
.by(0.2,{orthoHeight:-350})
.by(0.13,{orthoHeight:450})
.by(0.1,{orthoHeight:-100})
.start();
tween(main_camera.node)
.to(0.11,{angle:1})
.to(0.21,{angle:-1})
.to(0.11,{angle:0})
.start();
```
效果：

![效果](./imgs/v1.0.0/01.gif)
