# 卡密授权系统 - Railway 部署版本

这是一个卡密授权系统的服务器端，用于生成和验证卡密。

## 功能特性

- 卡密生成和管理
- 卡密验证和机器绑定
- Web管理界面
- 多程序支持
- 账户管理系统

## 快速部署到 Railway

### 方法一：通过 GitHub 部署（推荐）

1. **创建 GitHub 仓库**
   - 登录你的 GitHub 账号
   - 点击右上角的 "+" 号，选择 "New repository"
   - 仓库名称填写：`cardkey-auth-system`
   - 选择 "Public" 或 "Private"
   - 点击 "Create repository"

2. **上传文件到 GitHub**
   
   在本地 PowerShell 中执行：
   ```powershell
   cd deploy-railway
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/你的用户名/cardkey-auth-system.git
   git push -u origin main
   ```

3. **在 Railway 上部署**
   
   - 访问 [railway.app](https://railway.app)
   - 登录或注册账号
   - 点击 "New Project"
   - 选择 "Deploy from GitHub repo"
   - 选择刚创建的 `cardkey-auth-system` 仓库
   - Railway 会自动检测 Node.js 项目并开始部署
   - 等待部署完成（通常需要 1-2 分钟）

4. **获取部署地址**
   
   - 部署完成后，在 Railway 项目页面点击 "Domains"
   - 复制显示的 URL（例如：`https://your-app.railway.app`）
   - 这个地址就是你的服务器地址

### 方法二：直接在 Railway 上部署

1. 访问 [railway.app](https://railway.app) 并登录
2. 点击 "New Project" -> "Provision"
3. 选择 "Node.js"
4. 上传 `deploy-railway` 文件夹中的所有文件
5. 点击 "Deploy"

## 部署后配置

### 1. 修改客户端服务器地址

部署成功后，需要修改客户端的配置文件，将服务器地址更新为 Railway 提供的 URL。

编辑 `config.json` 文件：
```json
{
  "server_url": "https://your-app.railway.app"
}
```

### 2. 测试部署

访问你的 Railway URL，应该能看到管理界面：
```
https://your-app.railway.app
```

### 3. 创建管理员账户

首次访问时，使用以下默认账户登录：
- 账号：`xpb`
- 密码：`xpb@04103013`

## API 端点

- `POST /api/generate-key` - 生成卡密
- `POST /api/verify-key` - 验证卡密
- `POST /api/check-machine` - 检查机器绑定
- `POST /api/bind-machine` - 绑定机器
- `GET /api/keys` - 获取所有卡密
- `GET /api/programs` - 获取所有程序列表
- `POST /api/login` - 管理员登录

## 数据持久化

Railway 会自动处理数据持久化，你的卡密和账户数据会保存在云端。

## 监控和管理

- 在 Railway 控制台可以查看日志、监控性能
- 可以随时重新部署或回滚版本
- 支持自定义域名

## 故障排查

如果部署失败，检查：
1. `package.json` 中的依赖是否正确
2. `server.js` 是否能正常运行
3. Railway 日志中是否有错误信息

## 注意事项

- Railway 免费版有一定的资源限制
- 建议定期备份数据
- 保护好管理员账户密码
- 定期更新依赖包

## 支持

如有问题，请查看 Railway 文档或联系技术支持。
