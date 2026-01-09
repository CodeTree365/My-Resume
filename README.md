# 我的个人简历网站

这是一个响应式、炫酷而优雅的个人简历网页，适用于电脑和手机，无需联网，纯前端HTML+CSS+JavaScript实现。

## 演示

[网页演示地址](https://yourusername.github.io/your-repo-name)

在手机、平板或电脑上查看该网页。

## 项目结构

- `config/config.js`：项目的配置文件，包含所有个人信息和内容
- `CSS/`：样式文件，包括主要的CSS代码和动画CSS代码
- `JS/`：JavaScript脚本文件，包括主要的JS代码和引用库
- `images/`：图片资源
- `svg/`：图标文件
- `index.html`：网页入口文件

## 配置

在`./config/config.js`文件中配置您的信息以自动生成属于您自己的网页，遵循JavaScript对象声明规范，注意格式，对象变量中间不要漏写逗号，对象变量结尾不要多写逗号。

## 部署到GitHub Pages

1. 在本地初始化Git仓库（如果还没有）：
   ```bash
   cd D:\project\Resume
   git init
   ```

2. 添加所有文件到Git：
   ```bash
   git add .
   ```

3. 提交更改：
   ```bash
   git commit -m "Initial commit"
   ```

4. 创建一个GitHub仓库，然后将本地仓库推送到GitHub：
   ```bash
   git remote add origin https://github.com/yourusername/your-repo-name.git
   git push -u origin main
   ```

5. 在GitHub仓库设置中启用GitHub Pages：
   - 进入您的GitHub仓库
   - 点击"Settings"选项卡
   - 在左侧菜单中选择"Pages"
   - 在"Branch"下拉菜单中选择"main"或"master"分支
   - 点击"Save"按钮

这样，您的简历网站就会在GitHub Pages上部署成功，并且可以通过`https://yourusername.github.io/your-repo-name`访问。

## 后期修改

对于后期修改，您只需要：
- 修改`config.js`文件来更新个人信息
- 或者修改其他文件来调整样式和功能
- 然后提交更改并推送到GitHub，GitHub Pages会自动更新