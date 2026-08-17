# 部署到 GitHub Pages 指南

## 方法一：使用 Git 命令行（推荐）

### 1. 创建 GitHub 仓库
1. 登录 GitHub (https://github.com)
2. 点击右上角 "+" → "New repository"
3. 输入仓库名称，例如 `p2p-chatroom`
4. 选择 Public（公开）
5. 点击 "Create repository"

### 2. 推送代码到 GitHub
```bash
# 添加远程仓库（替换为你的 GitHub 用户名和仓库名）
git remote add origin https://github.com/YOUR_USERNAME/p2p-chatroom.git

# 推送到 GitHub
git push -u origin qwen-code-79a8b963-2640-4bcb-ac86-58b812c985c6:main
```

如果提示分支不存在，可以使用：
```bash
git branch -M main
git push -u origin main
```

### 3. 启用 GitHub Pages
1. 进入你的 GitHub 仓库页面
2. 点击 "Settings"（设置）
3. 在左侧菜单找到并点击 "Pages"
4. 在 "Build and deployment" 部分：
   - Source: 选择 "Deploy from a branch"
   - Branch: 选择 "main" 或 "master"，文件夹选择 "/ (root)"
5. 点击 "Save"

### 4. 访问你的网站
等待 1-2 分钟，GitHub 会自动部署。完成后你会看到类似这样的消息：
```
Your site is live at https://YOUR_USERNAME.github.io/p2p-chatroom/
```

## 方法二：使用 GitHub Desktop

1. 下载并安装 GitHub Desktop (https://desktop.github.com)
2. 将项目文件夹拖入 GitHub Desktop
3. 点击 "Publish repository"
4. 按照上述步骤 3 启用 GitHub Pages

## 方法三：手动上传

1. 在 GitHub 创建新仓库
2. 点击 "uploading an existing file"
3. 拖入 `index.html` 和 `README.md` 文件
4. 点击 "Commit changes"
5. 按照上述步骤 3 启用 GitHub Pages

## 验证部署

部署成功后：
1. 访问 `https://YOUR_USERNAME.github.io/p2p-chatroom/`
2. 打开浏览器的开发者工具（F12）查看控制台是否有错误
3. 在两个不同的浏览器标签页测试聊天功能

## 常见问题

### 页面显示 404
- 等待几分钟，GitHub Pages 需要时间构建
- 检查文件名是否为 `index.html`（区分大小写）
- 确认已在 Settings → Pages 中正确配置

### PeerJS 连接失败
- 确保使用 HTTPS（GitHub Pages 默认提供）
- 检查浏览器是否允许 WebRTC
- 某些企业网络可能阻止 P2P 连接

### 跨设备无法连接
- 确保两个设备都能访问互联网
- 某些 NAT 类型可能导致 P2P 连接困难
- 尝试使用相同的 WiFi 网络测试

## 自定义域名（可选）

1. 在 Settings → Pages → Custom domain 中添加你的域名
2. 在你的 DNS 提供商处添加 CNAME 记录
3. 等待 DNS 传播（最多 48 小时）
