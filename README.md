# FtpUtil — Java FTP 辅助代码

**中文** · [English](README.en.md)

本仓库保留一个基于 Apache Commons Net 的 FTP 工具类源码，用于业务系统中的文件传输辅助操作。

## 源码功能

- 创建 FTPClient、读取远端文件输入流；
- 列出目录、创建多级目录、上传及删除文件；
- 断开连接和流长度处理；
- 使用 dom4j 从 Map 等数据组织 XML 输入流。

## 集成状态

核心文件 [FtpUtil.java](FtpUtil.java) 当前声明公有类 `FtpUtils`，文件名需要与类名匹配。源码引用 Apache Commons Net、dom4j、Log4j 等组件，还存在重复或无法解析的 import（例如 `java.util.Mao` 和 `FTPReplay`）。没有 Maven/Gradle 清单、测试或可执行入口，因此它是历史源码片段，而非开箱即用的库。

若要复用，应先整理依赖、包路径和编译错误，再使用持有授权的本地测试 FTP 服务验证异常处理、连接和流释放。传统 FTP 不会加密传输；不应把生产凭据、业务文件或服务器信息写入示例。不要未经核实在真实服务上执行删除操作。

未发现独立许可证文件。
