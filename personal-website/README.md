# Personal website: how to edit and publish / 个人网站：编辑与发布说明

## Files / 文件
- `index.html`: English home page / 英文首页
- `research.html`, `essays.html`, `photography.html`, `contact.html`: English pages / 英文各栏目页
- `zh/`: the same five pages in Chinese / 中文版的同名五个页面
- `essays/`: English essays / 英文随笔
- `zh/essays/`: Chinese essays / 中文随笔
- `images/`: photos, shared by both versions / 照片（中英文版共用）
- `style.css`: design / 样式
- `cv.pdf`: **add your own CV with exactly this name** / 请放入你的简历，文件名必须是 cv.pdf

## 1. Fill in your details / 填写个人信息
Open each `.html` file in a text editor (VS Code is free) and search for `[`.
Every placeholder is in square brackets, e.g. `[Your Name]` / `[你的名字]`.
Lines marked `<!-- EDIT -->` / `<!-- 编辑 -->` explain what goes there.
The two language versions are separate files: change both when you update content.
中英文是两个独立文件，更新内容时两边都要改。

## 2. Publish on GitHub Pages (free) / 发布到 GitHub Pages（免费）
1. Create a GitHub account at github.com.
2. Click **New repository**, name it exactly `yourusername.github.io`, make it **Public**.
3. Click **uploading an existing file** and drag in everything: all `.html` files, `style.css`,
   `cv.pdf`, `README.md`, and the `essays`, `images` and `zh` folders. Click **Commit changes**.
4. **Settings → Pages** → Source: **Deploy from a branch**, branch **main**, folder **/ (root)** → **Save**.
5. A minute later: English at `https://yourusername.github.io`, Chinese at `https://yourusername.github.io/zh/`.

## Adding an essay / 添加随笔
English: copy `essays/first-essay.html`, rename, edit, and add a row to the list in `essays.html`.
中文：复制 `zh/essays/first-essay.html`，改名、编辑，再在 `zh/essays.html` 的列表加一行。
If an essay exists in both languages, point each page's language button (`lang-switch`) at the other.
同一篇有中英两版时，把各自页面右上角的语言按钮链接指向对方。

## Adding photos / 添加照片
1. Resize to about 2000 px on the long side, save as .jpg, put in `images/`.
2. English page (`photography.html`): replace a `<div class="photo-empty" ...>` with
   `<a href="images/photo1.jpg"><img src="images/photo1.jpg" alt="Description" loading="lazy"></a>`
3. 中文页（`zh/photography.html`）：同样替换，但路径前加 `../`：
   `<a href="../images/photo1.jpg"><img src="../images/photo1.jpg" alt="照片描述" loading="lazy"></a>`

## Fonts / 字体
English uses Nunito (rounded) from Google Fonts. Chinese uses the rounded system font on Macs
(圆体 Yuanti SC) and the standard Chinese font elsewhere. Google Fonts may load slowly in mainland China;
the site still works and falls back to system fonts.
