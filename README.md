# 祝龙哥生日快乐

这是一个纯前端、单文件的生日祝福页面，适合直接双击打开。

## 页面内容

- 生日标题和科研主题祝福文案
- 三段祝福按按钮顺序逐段展示
- 文案使用逐字出现效果
- 三段文案全部展示后，生日蛋糕和蜡烛动画出现
- 点击蜡烛可以吹灭或重新点亮
- 吹灭蜡烛时触发彩纸效果
- 点击页面空白位置会出现随机祝福气泡
- 最终阶段会播放一段程序化生日旋律
- 支持手机端和桌面端显示
- 支持系统的减少动态效果设置

## 文件结构

```text
birthday-wish/
└── index.html    # 页面、CSS、JavaScript 全部集中在此文件
```

## 本地打开

直接双击 `index.html`，或者在浏览器地址栏打开该文件即可，无需安装依赖，也无需启动后端服务。

## GitHub Pages 部署

1. 在 GitHub 新建一个仓库。
2. 将 `index.html` 和本 `README.md` 上传到仓库根目录。
3. 打开仓库的 `Settings`，进入 `Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. 选择 `main` 分支和 `/ (root)` 目录后保存。
6. 等待 GitHub Actions 完成部署，再打开生成的 Pages 地址。

## 修改祝福文案

打开 `index.html`，搜索以下代码：

```js
const messages = [
  '第一段祝福',
  '第二段祝福',
  '第三段祝福'
];
```

按顺序修改数组中的三段文字即可。建议保留三段结构，这样按钮流程和蛋糕出现时机不需要调整。

## 修改标题和落款

搜索以下 HTML 内容：

```html
<h1 id="birthday-title">祝龙哥<br class="mobile-break"><span>生日快乐！</span></h1>
<p class="signature" id="signature" hidden>Happy Birthday · 探索不止，答案终会抵达</p>
```

可以直接替换标题或落款文字。`mobile-break` 用于移动端标题换行，建议保留。

## 修改颜色

页面顶部的 `:root` 中集中定义了主要颜色：

```css
:root {
  --paper: #fff9ef;
  --ink: #2d2a32;
  --coral: #f25f5c;
  --teal: #247b7b;
  --yellow: #ffd166;
}
```

修改这些变量即可调整页面整体配色。

## 注意事项

- 页面没有使用外部图片、字体或 JavaScript 库，部署到 GitHub Pages 后可直接访问。
- 浏览器首次播放旋律需要用户点击按钮，这是浏览器对自动播放音频的限制。
- 如果修改了代码后 GitHub Pages 没有立即更新，通常等待几分钟或执行硬刷新即可。
