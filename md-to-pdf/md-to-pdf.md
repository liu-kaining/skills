# Markdown 转 PDF

将 Markdown 文件转换为排版精美的 PDF，完美支持中文、英文、数字混排。

用户输入: $ARGUMENTS

## 执行步骤

### 1. 确认输入文件

如果用户没有提供文件路径，用 Glob 列出当前目录下的 `.md` 文件供选择。

确认文件存在后，读取内容。

### 2. 安装依赖

在 `/tmp/md2pdf_deps` 目录下统一安装，避免污染用户项目：

```bash
mkdir -p /tmp/md2pdf_deps
cd /tmp/md2pdf_deps && npm install marked playwright >/dev/null 2>&1
```

如果 Playwright 的 Chromium 未安装：

```bash
cd /tmp/md2pdf_deps && npx playwright install chromium >/dev/null 2>&1
```

### 3. 生成 HTML

用 Node.js 的 `marked` 库将 Markdown 转为 HTML，套用以下打印样式模板：

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<title>文档标题</title>
<style>
@page{size:A4;margin:12mm 14mm}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:"PingFang SC","Noto Sans CJK SC","Source Han Sans SC","Microsoft YaHei",sans-serif;color:#111;line-height:1.6;background:#fff}
.wrap{max-width:780px;margin:0 auto;padding:20px 32px}
h1{font-size:22px;margin:0 0 3px;font-weight:700}
h2{font-size:14.5px;margin:14px 0 5px;padding-bottom:2px;border-bottom:1px solid #aaa;font-weight:700}
h3{font-size:13px;margin:10px 0 3px;font-weight:700}
h4{font-size:12px;margin:8px 0 2px;font-weight:700}
p{margin:4px 0;font-size:11.5px}
ul,ol{margin:3px 0 7px 16px;padding:0}
li{margin:0 0 3px;font-size:11.5px}
strong{font-weight:700}
a{color:#0b69c7;text-decoration:none}
</style>
</head>
<body><div class="wrap">{{MARKDOWN_BODY}}</div></body></html>
```

将生成的 HTML 写入临时文件 `/tmp/md2pdf_XXXXXX.html`。

### 4. 用 Playwright 导出 PDF

```javascript
const { chromium } = require('playwright');
(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file:///tmp/md2pdf_XXXXXX.html', { waitUntil: 'networkidle' });
  await page.waitForTimeout(2000);
  await page.pdf({
    path: '输出路径.pdf',
    format: 'A4',
    printBackground: true,
    margin: { top: '12mm', bottom: '12mm', left: '14mm', right: '14mm' }
  });
  await browser.close();
})();
```

### 5. 清理并输出

删除临时 HTML 文件，告知用户 PDF 路径。

## 可选参数

用户可以通过以下方式微调：

- **去除分割线**: 在 HTML 中加 `hr{display:none}`
- **字体大小**: 修改 `p` 和 `li` 的 `font-size`（默认 11.5px）
- **页面边距**: 修改 `@page` 的 `margin`（默认 12mm 上下，14mm 左右）
- **页面大小**: 修改 `@page` 的 `size`（默认 A4）

如果用户要求"压到 1 页"或"压到 2 页"，通过调整字体大小和边距实现。

## 注意事项

- macOS 系统优先使用 PingFang SC 字体
- 所有 npm 操作统一在 `/tmp/md2pdf_deps` 进行，不污染用户项目
- 输出 PDF 默认保存在与输入 Markdown 文件相同目录，文件名相同只是后缀改为 `.pdf`
- 如果用户指定了输出路径，使用用户指定的路径
