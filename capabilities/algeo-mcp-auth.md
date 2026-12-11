# 大角账号授权与 App ID

1. **连接并授权。** 客户端未加载大角 MCP 时，添加 Streamable HTTP 服务 `https://api.dajiaoai.com/mcp`。首次使用或登录失效时，请用户完成 OAuth 授权。
2. **查询应用。** 按 MCP 工具描述读取当前授权绑定应用的名称和 `appId`。鉴权报域名不匹配时，查询应用白名单并核对实际主机名。
3. **初始化 SDK。** 将非空 `appId` 传入编辑和演示实例的 `auth.appId`。OAuth 凭据由客户端管理。若无法取得有效值，先说明阻塞原因。
