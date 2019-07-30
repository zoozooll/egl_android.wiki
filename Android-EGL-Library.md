### 简介
EGL是运行OpenGL的环境库，目前支持Open GL的有
* [GLFW](https://www.glfw.org/)  轻量的库，跨平台，目前比较常用的开源库
* [SDL](https://www.libsdl.org/index.php)  目前版本是SDL2，跨平台比较。同时包含的内容比较多，包括声音Audio
* [EGL](https://www.khronos.org/egl) 用于opengles的库，跨平台性比较差，但是目前windows和移动设备都支持
* [Free GLUT](http://freeglut.sourceforge.net/) 包含了窗口库

另外支持Open GL ES的EGL比较好, android以及iOS支持的也是用EGL。

### 基本流程
创建流程，在EGL中基本要素为**EGLDisplay**, **EGLContext**, **EGLSurface**：

`eglGetDisplay(EGL_DEFAULT_DISPLAY) `

获得`EGLDisplay`对象，传入的参数为`native_display`，通常为显示设备的display id。默认传入参数为`EGL_DEFAULT_DISPLAY`实际上是一个为`0`的值。可以这样理解，参数是系统的显示设备的id, 而返回的是用于OpenGL的显示对象。

`eglInitialize(
        EGLDisplay dpy,
        int[] major,
        int majorOffset,
        int[] minor,
        int minorOffset
    )` 

初始化egl环境。传入参数为EGLDisplay；out的参数major， minor为version，是表示GL(GLES)的版本；返回参数为bool类型，成功返回true, 失败返回false。

`eglChooseConfig(`
        `EGLDisplay dpy,`
        `int[] attrib_list,`
        `int attrib_listOffset,`
        `EGLConfig[] configs,`
        `int configsOffset,`
        `int config_size,`
        `int[] num_config,`
        `int num_configOffset`
    `)` 
配置EGL参数。设置OpenGL环境的主要参数，包括EGL client版本（2.0/3.0/3.1等）RED, GREEN, BLUE, ALPHA各种颜色通道的位宽，采样方式，以及扩展属性等。这个参数配置直接影响到OpenGL的使用状况以及性能状况。

`eglCreateContext(`
        `EGLDisplay dpy,`
        `EGLConfig config,`
        `EGLContext share_context,`
        `int[] attrib_list,`
        `int offset`
    `)`  

创建EGLContext对象。

`eglCreateWindowSurface(EGLDisplay dpy,`
        `EGLConfig config,`
        `Object win,`
        `int[] attrib_list,`
        `int offset`
    `)` 

创建EGLSurface。参数`win`是传来的用于显示的硬件抽象，在android中可以传入Surface, SurfaceHolder,以及SurfaceTexture,在NDK中可以传入window对象。

渲染流程：
当以上3各基本要素都创建好了之后，再调用这个函数，就能开始渲染

`eglMakeCurrent(eglDisplay, mEGLSurface, mEGLSurface, eglContext)`

这是一个绑定当前的EGLContext, EGLSurface和EGLDisplay对象的函数。当调用了这个之后才能进行各种OpenGL的操作。这个函数也可以在多个不同的EGLDisplay, EGLContext, EGLSurface之间进行切换。

每一次操作完成，例如每一帧画完成，都要调用一次swap buffer的函数，把缓存提交给显示层：

`eglSwapBuffers(eglDisplay, mEGLSurface)`

销毁:安装创建顺序销毁各种EGL的对象

`eglDestroySurface(eglDisplay, mEGLSurface)`

注意这个函数只销毁了EGLSurface对象，而不是销毁EGLDisplay对象。

`eglDestroyContext(display, context)`

注意这个函数只销毁了EGLContext对象，而不是销毁EGLDisplay对象。

`eglTerminate(mEglDisplay)`
销毁EGLDisplay对象。EGL流程结束

所有的流程都在下图的流程中
![EGL](https://github.com/zoozooll/egl_android/blob/master/docs/EGL.svg)