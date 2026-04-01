# 重庆江津有机蔬菜基地官网

极简静态官网，适用于有机蔬菜基地展示产品、报价和联系方式。

## 📁 文件结构

```
organic-vegetables/
├── index.html          # 首页
├── products.html       # 产品中心
├── about.html          # 关于我们
├── contact.html        # 联系我们
├── styles.css          # 统一样式表
└── README.md           # 说明文档
```

## 🚀 快速开始

### 方法1：本地直接打开
1. 双击 `index.html` 即可在浏览器中打开网站
2. 无需安装任何服务器，所有页面均可正常浏览

### 方法2：使用本地服务器（推荐）
使用 Python 启动本地服务器：
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```
然后在浏览器中访问：`http://localhost:8000`

### 方法3：使用 VS Code Live Server
1. 在 VS Code 中安装 "Live Server" 插件
2. 右键点击 `index.html`，选择 "Open with Live Server"

## 📝 自定义修改指南

### 1️⃣ 修改基本信息

#### 修改基地名称和地址
在所有 HTML 文件中搜索并替换：
- `重庆江津有机蔬菜基地` → 改为您的基地名称
- `重庆江津区XX镇XX村` → 改为您的详细地址

#### 修改联系方式
在所有 HTML 文件中搜索并替换：
- `023-12345678` → 改为您的真实电话
- `cqyjsc2026` → 改为您的微信号

### 2️⃣ 添加图片

#### 首页 Banner 背景图
1. 准备一张基地实拍图（建议尺寸：1920x800像素）
2. 将图片放入网站目录（建议创建 `images` 文件夹）
3. 打开 `styles.css` 文件，找到第 76 行附近：

```css
/* 取消下面几行的注释，并修改图片路径 */
.hero {
    background-image: url('images/hero-bg.jpg');
    background-size: cover;
    background-position: center;
}
```

#### 产品图片
在 `products.html` 中，每个产品有两个图片占位符：

```html
<div class="product-image-placeholder">
    <!-- 此处插入产品实拍图1 -->
    <p class="placeholder-text">花生芽种植状态图</p>
</div>
```

替换为：
```html
<div class="product-image-placeholder">
    <img src="images/peanut-sprout-1.jpg" alt="花生芽种植状态" style="width:100%; height:100%; object-fit:cover;">
</div>
```

#### 关于我们页面的基地实拍图
在 `about.html` 中，找到图片占位符并替换为真实图片：

```html
<div class="gallery-placeholder">
    <p>基地整体环境</p>
</div>
```

替换为：
```html
<div class="gallery-placeholder">
    <img src="images/base-1.jpg" alt="基地整体环境" style="width:100%; height:100%; object-fit:cover;">
</div>
```

#### 微信二维码
在 `contact.html` 中添加您的微信二维码：

```html
<div class="qr-placeholder">
    <img src="images/wechat-qr.jpg" alt="微信二维码" style="max-width:100%; max-height:100%;">
</div>
```

### 3️⃣ 修改价格

在 `products.html` 中找到价格区域（搜索 "价格详情"），直接修改价格数值：

```html
<div class="price-item">
    <span class="price-label">批发价</span>
    <span class="price-value">4.5-5.5元/斤</span>  <!-- 修改这里 -->
    <span class="price-note">50斤起批</span>
</div>
```

### 4️⃣ 添加新产品

在 `products.html` 中，已经预留了2个新品位置（豌豆苗、瓢儿白）。

修改步骤：
1. 找到对应的产品卡片（搜索 "新品预留"）
2. 修改产品名称：`<h2>🌱 新品预留 - 豌豆苗</h2>` → `<h2>🌱 豌豆苗</h2>`
3. 修改产品描述
4. 更新价格信息
5. 添加产品图片
6. 移除 `product-placeholder` 类（让透明度恢复正常）

### 5️⃣ 修改颜色主题

如果想更改网站主色调，在 `styles.css` 中修改以下颜色值：

```css
/* 主绿色：#2d5016 */
/* 次绿色：#4a7c2d */
/* 浅绿色：#90ee90 */
```

全局搜索并替换这些颜色代码即可。

## 🌐 部署到线上

### 方法1：GitHub Pages（免费）
1. 在 GitHub 创建新仓库
2. 上传所有文件
3. 在仓库设置中启用 GitHub Pages
4. 访问：`https://你的用户名.github.io/仓库名`

### 方法2：阿里云/腾讯云轻量服务器
1. 购买轻量应用服务器（低配即可）
2. 安装 Nginx 或 Apache
3. 将所有文件上传到网站根目录
4. 绑定域名（可选）

### 方法3：Vercel/Netlify（免费，推荐）
1. 注册 Vercel 或 Netlify 账号
2. 连接 GitHub 仓库或直接拖拽文件夹
3. 自动部署，获得免费域名

## 📱 手机端测试

网站已完全适配手机端，建议测试：
- iPhone Safari 浏览器
- Android Chrome 浏览器
- 微信内置浏览器

在电脑浏览器中，按 F12 打开开发者工具，点击手机图标进行响应式测试。

## ✅ SEO 优化建议

每个页面已包含基础 SEO 标签：
- `<title>` - 页面标题
- `<meta name="description">` - 页面描述
- `<meta name="keywords">` - 关键词

建议根据实际情况修改这些内容，提高搜索引擎排名。

## 🔧 常见问题

### Q: 图片显示不出来？
A: 检查图片路径是否正确，确保图片文件与 HTML 文件的相对位置正确。

### Q: 手机端导航菜单显示不全？
A: 这是正常的，手机端导航会自动调整为纵向排列。

### Q: 如何接收表单提交的数据？
A: 当前表单仅显示提示信息，不会实际发送数据。如需接收数据，需要：
1. 使用第三方表单服务（如 Formspree、腾讯问卷）
2. 搭建后端服务器接收数据
3. 使用 Google Forms 嵌入

### Q: 能添加在线支付功能吗？
A: 当前为纯静态网站，不支持在线支付。建议：
1. 引导客户添加微信/电话联系
2. 使用第三方收款码
3. 如需完整电商功能，建议使用微店、有赞等平台

## 📞 技术支持

如需修改或遇到问题，可以：
1. 参考本文档自行修改（代码有详细注释）
2. 找熟悉 HTML/CSS 的朋友帮忙
3. 在线搜索相关教程

## 📄 许可说明

本网站模板可自由使用和修改，无需署名。
建议保留代码注释，方便后期维护。

---

**祝您生意兴隆！🌱**
