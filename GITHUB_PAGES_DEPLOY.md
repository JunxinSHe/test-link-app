# GitHub Pages 部署指南

## 优势

- **完全免费**：GitHub Pages 是完全免费的服务
- **自动HTTPS**：默认提供HTTPS支持
- **易于部署**：与GitHub仓库集成，自动部署
- **全球CDN**：GitHub Pages使用全球CDN加速
- **无需配置**：无需复杂的服务器配置

## 部署步骤

### 1. 创建GitHub仓库

1. **登录GitHub**：访问 https://github.com 并登录
2. **创建新仓库**：
   - 点击右上角的 `+` 图标
   - 选择 `New repository`
   - **Repository name**：输入仓库名称（如 `test-link-app`）
   - **Description**：输入描述（如 "测试链接PWA应用"）
   - **Visibility**：选择 `Public`（公共仓库）
   - 勾选 `Add a README file`
   - 点击 `Create repository`

### 2. 克隆仓库到本地

1. **复制仓库URL**：
   - 在仓库页面，点击 `Code` 按钮
   - 复制HTTPS或SSH URL

2. **克隆仓库**：
   ```bash
   # 使用HTTPS
   git clone https://github.com/yourusername/test-link-app.git
   
   # 或使用SSH
   git clone git@github.com:yourusername/test-link-app.git
   ```

### 3. 上传项目文件

1. **进入仓库目录**：
   ```bash
   cd test-link-app
   ```

2. **复制项目文件**：
   将以下文件复制到仓库目录：
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
   - `icons/` 目录（包含所有图标文件）

3. **检查文件结构**：
   ```
   test-link-app/
   ├── index.html
   ├── manifest.json
   ├── service-worker.js
   ├── icons/
   │   ├── icon-192x192.png
   │   ├── icon-512x512.png
   │   ├── icon-maskable-192x192.png
   │   └── icon-maskable-512x512.png
   └── README.md
   ```

### 4. 提交并推送代码

1. **初始化git（如果需要）**：
   ```bash
   git init
   git remote add origin https://github.com/yourusername/test-link-app.git
   ```

2. **添加文件**：
   ```bash
   git add .
   ```

3. **提交代码**：
   ```bash
   git commit -m "Initial commit: PWA test link app"
   ```

4. **推送代码**：
   ```bash
   git push -u origin main
   ```

### 5. 配置GitHub Pages

1. **进入仓库设置**：
   - 在仓库页面，点击 `Settings` 选项卡
   - 点击左侧导航栏的 `Pages`

2. **配置构建和部署**：
   - **Source**：选择 `Deploy from a branch`
   - **Branch**：选择 `main` 分支，`/ (root)` 目录
   - 点击 `Save`

3. **等待部署完成**：
   - GitHub会自动构建和部署你的应用
   - 部署完成后，页面会显示部署状态和访问URL

4. **获取访问URL**：
   - 部署完成后，你会看到类似 `https://yourusername.github.io/test-link-app/` 的URL
   - 复制这个URL，这就是你的PWA应用地址

### 6. 验证部署

1. **访问应用**：
   - 在浏览器中访问生成的URL
   - 检查应用是否正常加载

2. **测试PWA功能**：
   - 检查是否出现 "添加到主屏幕" 提示
   - 测试点击 "打开应用" 按钮是否跳转到H5链接
   - 测试离线访问功能

3. **检查HTTPS**：
   - 确认URL使用 `https://` 协议
   - 浏览器地址栏应该显示安全锁图标

## 注意事项

1. **文件路径**：确保所有文件路径正确，特别是图标路径
2. **CORS**：GitHub Pages默认支持CORS，无需额外配置
3. **缓存**：GitHub Pages有缓存机制，更新文件后可能需要等待几分钟才能看到更改
4. **流量限制**：GitHub Pages有一定的流量限制，但对于小型应用足够使用
5. **自定义域名**：如果需要使用自定义域名，可以在GitHub Pages设置中配置

## 故障排查

1. **部署失败**：
   - 检查文件结构是否正确
   - 检查是否有语法错误
   - 查看GitHub Actions日志

2. **应用无法访问**：
   - 检查仓库是否为公共仓库
   - 检查GitHub Pages设置是否正确
   - 等待几分钟后重试（可能是缓存问题）

3. **PWA安装提示不出现**：
   - 确保使用HTTPS
   - 检查manifest.json配置是否正确
   - 检查Service Worker是否注册成功

4. **图标不显示**：
   - 检查图标路径是否正确
   - 检查图标文件是否已上传
   - 清除浏览器缓存

## 更新应用

1. **修改文件**：在本地修改文件
2. **提交更改**：
   ```bash
   git add .
   git commit -m "Update: description of changes"
   git push
   ```
3. **等待部署**：GitHub Pages会自动重新部署
4. **验证更新**：访问应用URL检查更改是否生效

## 总结

GitHub Pages是部署PWA应用的理想选择，特别是对于小型应用和个人项目。它完全免费，配置简单，自动支持HTTPS，并且提供全球CDN加速。

按照上述步骤操作，你可以在几分钟内完成PWA应用的部署，用户可以通过生成的URL访问应用并将其安装到桌面。