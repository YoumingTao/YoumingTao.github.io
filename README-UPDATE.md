# 主页更新说明

这是可以直接放到 GitHub Pages 仓库根目录的静态网站，保留 `.nojekyll`，不需要安装依赖或运行构建。

## 页面

- `index.html`：Home 页面，包含 Biography、Research Area 和 Openings 提示框
- `publications.html`：Conference Papers 在前，Journal Papers 在后
- `grants-awards.html`：Grants & Funding、Awards & Honors
- `service.html`：Conference Service 与 Journal Service 两组

四页共用样式与导航。双击 `index.html` 也可以本地浏览；本地预览不依赖外网。

论文直接在 `publications.html` 里维护，Conference 和 Journal 各有一个列表。网页按 HTML 中的顺序显示论文，并自动生成编号、年份分隔线和左侧年份目录。

## 切页与缩放

普通点击主导航时，保留当前文档和阅读窗口，只切换该页内容、标题与页内目录，让浏览器缩放继续保持。四个独立 HTML 页面仍可直接打开；在新标签页打开链接也使用独立页面。

直接打开本地 HTML 时，地址通过 `?page=service.html` 等参数记录所选页面，浏览器前进/后退和保存书签均可使用。发布到 GitHub Pages 后，地址仍为四个独立 HTML 页面的实际路径。

添加或修改论文不需要运行任何同步脚本。保存 `publications.html` 后刷新网页即可；发布时也只需提交这一个改动文件。从其他页面点击 Publications 时也会自动读取这份 HTML。

其他三个页面（Home、Grants & Awards、Service）仍可编辑对应 HTML；编辑这些页面后运行 `node scripts/update-page-data.mjs` 同步切页内容。只调整样式时不需要更新内容缓存。

## 论文维护

打开 `publications.html`，搜索“添加新的会议论文”或“添加新的期刊论文”。复制一整段 `<li class="publication" ...> ... </li>`，粘贴在对应列表的最上面，再修改内容。例如：

```html
<li class="publication" data-year="2027">
  <div class="paper-body">
    <div class="paper-title">
      <span class="venue">ICML'27</span> 论文标题
      <a href="https://论文链接" target="_blank" rel="noopener noreferrer">[link]</a>
    </div>
    <strong>Youming Tao</strong>, 其他作者<br>
    <em>会议或期刊的完整发表信息</em>
  </div>
</li>
```

年份只在 `data-year="2027"` 填写一次。会议论文放在 Conference Papers 的列表，期刊论文放在 Journal Papers 的列表。

显示顺序完全按照 HTML 的先后顺序，程序不会重新排序。习惯新的放最上面，就把新条目放在对应列表顶部。Conference 和 Journal 分别从 1 自动编号，不填写 `value` 或手动序号。

程序根据每篇论文的 `data-year`，在相邻年份变化的位置自动画年份线，并生成目录中的年份。若同一年份分成不连续的几段，会在每一段前画线，目录仅保留该年份第一次出现的位置，以保留你安排的论文顺序。

作者加粗使用 `<strong>Youming Tao</strong>`；学生下划线使用 `<u>作者名</u>`；共一作使用 `<sup>✱</sup>`。链接继续使用普通的 `<a href="...">[link]</a>`，保留和原来相同的 HTML 写法。

会议和期刊缩写保留浅灰色标签背景和细边框，标签内文字与个人信息图标共用主题蓝色（#326da8）并加粗，例如 `<span class="venue">AIoT'26</span>`。受邀论文在标签外用方括号标注：`<span class="paper-type">[Invited Paper]</span>`，然后接论文标题。

获奖标注使用 `<br><strong class="award-note">Best Paper Award</strong>`，会自动显示为加粗的波尔多红。

保存后刷新网页即可；不用改编号、年份分隔线、目录或运行同步命令。旧版的 `data/publications.js` 已不参与论文显示。

## 屏幕适配

四个页面共用 `assets/css/site.css` 和 `assets/js/site.js`。布局和字号由 CSS 控制，浏览器仍可正常缩放。以下是浏览器缩放 100%、默认字号 16px 时的示例。宽度是浏览器窗口内部的 CSS 像素，页面上限包含左右内边距。

| 窗口宽度 | 页面宽度上限 | 正文 | 左栏 | 头像 |
| --- | --- | --- | --- | --- |
| 1440px | 1240px | 16px | 256px | 112px |
| 1920px | 1440px | 17px | 280px | 124px |
| 2560px 及以上 | 1680px | 18px | 300px | 136px |

窗口较窄时，页面会自动缩小到可用宽度。窗口宽度不超过 875px 时，个人资料移到正文上方。宽度不超过 512px 时，主导航收进 Menu。高度不超过 675px 时，顶部导航和目录随页面滚动，给正文留出空间。

桌面目录默认展开，过长时可在侧栏中滚动。窄屏或较矮的窗口默认折叠目录，点击 On this page 查看。目录的开合选择按页面区分，并分别记录宽屏和紧凑模式的状态。点击年份时，年份线和对应论文会一起进入视野。

修改导航高度时只需调整 CSS 中的 `--header-height`。脚本不向 CSS 回写导航栏高度。若修改导航或目录的切换条件，请同步调整样式表与脚本顶部的媒体查询。

Publications 和左侧目录均先 Conference、后 Journal，各类分别编号，论文显示顺序遵循 HTML 中的排列。

Awards 每条先列奖项名称，下一行列会议全称和缩写，日期在右侧。两次国家奖学金合并为一条，标明 2×，并保留两次获奖时间。

论文的 Best Paper、Oral 与 contributed talk 标注统一为加粗的波尔多红（#800020）。Service 采用单列列表，每条记录的名称与年份分别对齐，新增记录直接追加在对应角色的列表中。会议名称统一写成“全称（缩写）”，多届会议只显示起止年份（如 2023–2027），单届只显示一个年份。持续至今的期刊审稿年份写成 `2024–present` 等形式。Service 正文中的名称和年份均使用普通文字。

个人信息卡片和 Openings 统一使用细边框、小圆角；Openings 带主题蓝左边线和标题，正文与邮箱保持原样。论文标题使用半粗正体。Service 的角色标题使用浅蓝灰底色，Session Chair 在会议下列具体场次。Workshop Organizer 的 workshop 名称使用半粗体，下一行以 at the 引出所属会议，年份只在右侧显示。

## 原有文件

压缩包中的旧 Jekyll 文件已保留。当前发布以根目录四个 HTML 页面为准，`_pages/about.md` 不参与静态网页显示。
论文内容、作者、链接和个人资料均保留；原来尚未提供链接的论文仍显示原来的占位。

## 上传

解压后将本目录文件覆盖到 GitHub Pages 仓库根目录，提交并推送即可。压缩包本身不要放入仓库。
