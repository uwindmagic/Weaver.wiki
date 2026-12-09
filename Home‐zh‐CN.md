[English](https://github.com/uwindmagic/Weaver/wiki/Home) · **简体中文** · [项目仓库](https://github.com/uwindmagic/Weaver)

织网通过类型化端口连接用户工具，首个宿主集成目标是 Unreal Engine。公开仓库处于早期阶段，以下步骤适用于包含相应工具及样例的开发检出。

| 入口 | 内容 |
| --- | --- |
| [快速入门](#快速入门) | 打开字符计数器并核对原生事件。 |
| [网页工具契约](#网页工具契约) | 声明网页入口与输出端口。 |
| [客户端 SDK](#客户端-sdk) | 安装 CMake 包并链接客户端。 |
| [社区网页发布](#社区网页发布) | 了解自部署外链和平台托管。 |

## 快速入门

使用 Python 3.12 或更新版本，在 Weaver 检出根目录执行下面的命令。

```sh
python -B tools/weaver_project.py plugins/char-counter
```

在浏览器打开输出的 `viewUrl`，输入「织网」后点击「统计」，页面应显示 `2`。按 Ctrl+C 停止预览。在已构建的 WeaverHost 中打开同一计数器样例，重复操作后可在原生状态行核对 `counted = 2`。

### 交给编码代理

```text
从当前织网检出运行字符计数器，打开 viewUrl，输入「织网」并确认结果是 2。停止本次启动的预览进程，回报实际结果。
```

## 网页工具契约

项目可从 `index.html` 直接打开。需要指定公开目录和端口时，在项目根目录添加 `weaver.project.json`。

```json
{
  "schemaVersion": 1,
  "view": { "kind": "web", "root": "web", "entry": "index.html" },
  "outputs": { "counted": "integer" }
}
```

在网页完成计算时调用 `window.weaver?.emit('counted', count)`。普通展示可省略 `outputs`。

## 客户端 SDK

使用 C++20 工具链，从包含织网核心库的检出构建并安装 SDK。

```sh
cmake -S . -B build/engine -DCMAKE_BUILD_TYPE=Release
cmake --build build/engine --config Release
cmake --install build/engine --config Release --prefix build/sdk
```

客户端将安装目录加入 `CMAKE_PREFIX_PATH`，通过 `find_package(Weaver CONFIG REQUIRED)` 导入并链接 `Weaver::weaver`。宿主负责注册能力和连接端口。独立消费示例位于 `examples/client`。

## 社区网页发布

自部署作者可提交公共 HTTPS 地址。平台托管在服务端确认权益后接收静态网页资源，并为展板返回固定的发布版本地址。产品接线和公网可用范围以实际部署为准。
