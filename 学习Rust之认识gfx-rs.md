# gfx-rs

## 基础介绍

`gfx-rs`是Rust中的一个低级跨平台`图形抽象库`。它由以下`层`/`组件`组成

>gfx-hal

这是`gfx`的硬件抽象层：一种Vulkan-ic，主要是`unsafe`的API，可转换为本机图形后端。

> gfx-backend-*

其中包含各种平台的图形后端

- [Vulkan](https://github.com/gfx-rs/gfx/blob/master/src/backend/vulkan)
- [DirectX 12](https://github.com/gfx-rs/gfx/blob/master/src/backend/dx12)
and [11](https://github.com/gfx-rs/gfx/blob/master/src/backend/dx11)
- [Metal](https://github.com/gfx-rs/gfx/blob/master/src/backend/metal)
- [OpenGL 2.1+/ES2+](https://github.com/gfx-rs/gfx/blob/master/src/backend/gl)

>gfx-warden

这是一个数据驱动的参考测试框架，用于验证所有图形后端的一致性。

## 学习网站推荐

- 官方仓库，https://github.com/gfx-rs/gfx/

- 官方博客，https://gfx-rs.github.io/

![gfx blog](https://user-images.githubusercontent.com/18508817/49376601-abfa2600-f742-11e8-9003-0e3bbaf39071.png)

- 官方起步说明，https://github.com/gfx-rs/gfx/blob/master/info/getting_started.md

![image](https://user-images.githubusercontent.com/18508817/49376992-e7492480-f743-11e8-947e-e5e3f1a5a0df.png)
![image](https://user-images.githubusercontent.com/18508817/49377026-ffb93f00-f743-11e8-9236-ba4431723101.png)

- 官方推荐学习网站列表，https://github.com/gfx-rs/gfx/blob/master/info/research.md

![image](https://user-images.githubusercontent.com/18508817/49376885-ad781e00-f743-11e8-8c44-421027e15525.png)

## 运行案例

执行`cargo run`，并通过`--features {backend}`指明当前绘制后端，注意绘制后端的备选值只有`vulkan`, `dx12`, `dx11`, `metal`, or `gl`。

在假定你已经安装了所有的图形后端的必要依赖项，可以执行下面的案例代码，分别运行不同后端渲染案例。有关安装和使用的更多信息，请参阅[入门指南](https://github.com/gfx-rs/gfx/blob/master/info/getting_started.md)。
```sh
git clone https://github.com/gfx-rs/gfx
cd gfx/examples
# macOS
cargo run --bin quad --features metal
# vulkan
cargo run --bin quad --features vulkan
# Windows
cargo run --bin compute --features dx12 1 2 3 4
```

这将使用`Vulkan`后端运行`quad`示例，然后使用`DirectX 12`后端运行计算示例。

## 硬件抽象层

硬件抽象层（HAL）是一个精简的低级图形层，可将`API`调用转换为各种图形后端，从而实现跨平台支持。

该层的`API`基于`Vulkan API`，适用于更加`Rust-friendly`。

目前，`HAL`拥有`Vulkan`，`DirectX 12`，`Metal`和`OpenGL` / `OpenGL ES` / `WebGL`的后端。

`HAL`层由用户应用程序或库直接使用。 `HAL`还用于诸如[gfx-portability](https://github.com/gfx-rs/portability)之类的工作中。