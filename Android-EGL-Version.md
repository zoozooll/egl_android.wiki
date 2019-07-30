Android 适配的EGL API：


|   | Package  |   API|
| ------------ | ------------ | ------------ |
|EGL10 |javax.microedition.khronos.egl.EGL10   |1   |
|EGL11 |javax.microedition.khronos.egl.EGL11   |1   |
|EGL14 |android.opengl.EGL14   				   |17   |
|EGL15 |android.opengl.EGL15                   |29   |
|EGLExt|android.opengl.EGLExt                  |18	|

自从android 4.2(17), 年开始支持EGL14，而从android 29才开始支持EGL15，14和15之间最大的区别，多了`EGLSync` `EGLImage`类，而在新的API里没有`EGLContext`类，应该是一个新的可用于替代EGLSync的类。目前Jul 31, 2019未有机器适配Android 29.