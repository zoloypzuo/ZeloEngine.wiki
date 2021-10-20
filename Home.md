Welcome to the ZeloEngine wiki!

# Roadmap

## Python Prototype

* simple renderer (with PyOpenGL, PyGlfw)
    * directional light
    * texture
    * transform
* game framework
    * stategraph (event-driven, DSL driven)
    * b-tree (sub-tree, DSL driven)
    * entity & components
    * prefab
* GUI & editor
    * imgui (in-game editor)
    * PyQt5 (general editor)
    * scene editor
    * property editor
    * node editor
* physics
    * bullet
    * cyclone

## C++ Runtime

* forward renderer
* lua script support
* scene & transform tree

# Demo

* cyclone physics demo
* forward renderer demo
* TPS AI demo

# 特性规划

* [ ] DSL驱动引擎
    * [x] 多种脚本语言
        * [x] Lua
        * [ ] ~~Python~~
        * [ ] ~~C#~~
    * [x] DSL驱动引擎模块，避免编辑器
        * [x] 行为树
        * [x] 状态机
    * [ ] DSL驱动渲染管线
        * [ ] 可编程渲染管线
        * [ ] 可编程后处理脚本
* [ ] 渲染器原型
    * [ ] RHI
        * [x] OpenGL
        * [ ] OpenGLES
        * [ ] DirectX11
        * [ ] ~~DirectX12~~
        * [ ] ~~Vulkan~~
    * [x] 前向渲染
        * [x] 场景树
        * [x] 模型加载
        * [x] 应用贴图
        * [x] 基本光照
        * [x] 基本阴影
        * [x] 上帝相机
    * [ ] 进阶阴影优化
    * [ ] 材质编辑器
    * [ ] PBR
* [ ] 跨平台支持
    * [x] Windows 10
    * [x] Linux
    * [x] ~~Mac OS X~~
    * [ ] Android
    * [ ] ~~IOS~~
* [x] 游戏逻辑框架
* [x] 脚本支持
* [x] 物理
    * [x] 刚体动力学
    * [x] 碰撞检测
* [x] 寻路
* [ ] 骨骼动画  
* [ ] 多线程引擎架构
* [ ] 跨平台渲染架构
* [ ] 网络引擎
* [ ] 使用引擎完成一个游戏
