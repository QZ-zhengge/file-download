# Windows HTTP 文件分发工具

选择本地文件并启动 HTTP 下载，适合在测试局域网展示端到端流程。

## 项目结构

| 入口 | 负责什么 |
| --- | --- |
| [Form1.cs](Form1.cs) | 操作界面 |
| [HttpFileServer.cs](HttpFileServer.cs) | 监听、文件映射和下载响应 |
| [PublicIPHelper.cs](PublicIPHelper.cs) | 地址辅助 |
| [FileInfoItem.cs](FileInfoItem.cs) | 文件信息模型 |
| [Download.slnx](Download.slnx) | 解决方案 |

## 运行与验证

使用 Visual Studio 打开 Download.slnx 并构建。用测试文件、回环地址或受控网络验证监听和下载。
