### 简介
EGL是运行OpenGL的环境库，目前支持Open GL的有
* [GLFW](https://www.glfw.org/)  轻量的库，跨平台，目前比较常用的开源库
* [SDL](https://www.libsdl.org/index.php)  目前版本是SDL2，跨平台比较。同时包含的内容比较多，包括声音Audio
* [EGL](https://www.khronos.org/egl) 用于opengles的库，跨平台性比较差，但是目前windows和移动设备都支持
* [Free GLUT](http://freeglut.sourceforge.net/) 包含了窗口库

另外支持Open GL ES的EGL比较好, android以及iOS支持的也是用EGL。

### 基本流程
`eglGetDisplay(EGL_DEFAULT_DISPLAY) `： 获得`EGLDisplay`对象，传入的参数为`native_display`，通常为显示设备的display id。默认传入参数为`EGL_DEFAULT_DISPLAY`实际上是一个为`0`的值。

`eglInitialize(
        EGLDisplay dpy,
        int[] major,
        int majorOffset,
        int[] minor,
        int minorOffset
    )` ： 初始化egl环境。传入参数为EGLDisplay；out的参数major， minor为version，是表示GL(GLES)的版本；返回参数为bool类型，成功返回true, 失败返回false。

`eglChooseConfig(`
        `EGLDisplay dpy,`
        `int[] attrib_list,`
        `int attrib_listOffset,`
        `EGLConfig[] configs,`
        `int configsOffset,`
        `int config_size,`
        `int[] num_config,`
        `int num_configOffset`
    `)` ： 配置EGL参数。设置OpenGL环境的主要参数，包括EGL client版本（2.0/3.0/3.1等）RED, GREEN, BLUE, ALPHA各种颜色通道的位宽，采样方式，以及扩展属性等。