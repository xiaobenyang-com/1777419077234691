# Maven依赖管理服务器 mvn-mcp-server

Maven MCP Server是一个通过自然语言交互的AI驱动Maven依赖管理工具，提供版本检查、安全扫描和依赖分析功能。
null## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| check_version_tool | Check a Maven version and get all version update information in a single call |
| check_version_batch_tool | Process multiple Maven dependency version checks in a single batch request |
| list_available_versions_tool | List all available versions of a Maven artifact grouped by minor version tracks |
| scan_java_project_tool | Java-specific tool for scanning Maven projects for vulnerabilities |
| analyze_pom_file_tool | Analyze a single Maven POM file without scanning the entire workspace |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777419077234691](https://mcp.xiaobenyang.com/inspector/1777419077234691)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777419077234691](https://mcp.xiaobenyang.com/inspector/1777419077234691)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "Maven依赖管理服务器": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777419077234691/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "Maven依赖管理服务器": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777419077234691/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "Maven依赖管理服务器": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777419077234691",
          },
          "transport": "stdio"
        }
      }
}

```
