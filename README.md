![中文展示图](https://raw.githubusercontent.com/ghmumuyuki/AO3-First-Tag-Filter-Blocker/38a31eb5f4a70a316c5a952acdb324733bdb6d39/images/IMG_20261231_002103.jpg)
First Tag Filter & Blocker 是一款专为 Archive of Our Own 设计的浏览器扩展。

在 AO3 搜索时，经常会遇到喜欢的角色或 CP 只是作为配角出现在 tag 列表。本插件通过首位有效标签过滤与多层级屏蔽，帮你精准找到自推中心向的作品。

✨ 功能列表：

1. 首位有效标签过滤： 输入关键词并点击 ▶，扩展会跳过评分、警告、Fandom 等固定元数据标签，仅检查作品的第一个有效标签。若该标签包含设定关键词则保留作品，点击 ⏸ 恢复原状。
2. 生成排除链接： 可批量将本地屏蔽名单中的标签写入 AO3 原生的 "work_search[excluded_tag_names]" 参数中，生成新的筛选链接。
3. 多层级屏蔽系统： 支持屏蔽特定作品（点击卡片右上角折角）、作者、Fandom、关系、角色或标签（点击 🚫 图标）。手动输入的关键词采用包含匹配，范围为标题、摘要、作者名及所有 Tag。
4. 模糊搜索： 在屏蔽管理与标签选择面板中，内置支持拼音及英文首字母的检索功能（如输入 "sc" 可匹配相应标签）。
5. 自动补位： 当页面可见作品少于 20 条时，该功能可自动请求后续 AO3 页面，抓取符合规则的作品补充至当前列表，并在原页面对抓取项进行隐藏以防重复。
6. 界面与交互： 提供可拖拽的悬浮启动器（支持在阅读页隐藏）。标签选择界面采用胶囊式设计。支持中英文切换、颜色自定义（含预设与 HEX 输入）、面板位置保存。
7. 数据管理： 提供屏蔽列表的导入与导出功能，便于本地备份与跨设备迁移。

⚙️ 工作原理与注意事项：

本扩展仅在包含作品列表的页面运行。所有过滤与屏蔽均在本地浏览器完成，不修改 AO3 原生搜索条件。

启用「自动补位」时，扩展会发起网络请求获取后续页面数据，建议在网络稳定时使用。

⚠️ 生效范围：

1. https://archiveofourown.org/
2. https://www.archiveofourown.org/

仅在上述官方域名生效，第三方镜像或反代域名下扩展不运行。

🔒 隐私与安全：

所有过滤词、屏蔽列表及设置均存储在浏览器的本地存储（LocalStorage）中。扩展不收集、不上传任何个人数据。

---
![English Preview](https://raw.githubusercontent.com/ghmumuyuki/AO3-First-Tag-Filter-Blocker/38a31eb5f4a70a316c5a952acdb324733bdb6d39/images/IMG_20261231_220238.jpg)
First Tag Filter & Blocker is a browser extension designed specifically for Archive of Our Own.

When searching on AO3, you may often find works where your favorite characters or ships appear only as supporting characters in the tag list. This extension helps you find works centered on your favorite characters or ships more precisely through first effective tag filtering and a multi-level blocking system.

✨ Features:

1. First Effective Tag Filtering: Enter a keyword and click ▶. The extension skips fixed metadata tags such as ratings, warnings, and Fandoms, and checks only the first effective tag of each work. Works are kept if that tag contains your specified keyword. Click ⏸ to restore the original results.
2. Generate Exclusion Links: Batch-add tags from your local blocklist to AO3's native "work_search[excluded_tag_names]" parameter to generate a new filtered search link.
3. Multi-Level Blocking System: Block individual works (by clicking the folded corner in the upper-right corner of a work card), authors, Fandoms, relationships, characters, or tags (by clicking the 🚫 icon). Manually entered keywords use partial matching and are checked against titles, summaries, author names, and all tags.
4. Fuzzy Search: The blocklist management and tag selection panels include built-in search supporting Chinese Pinyin and English initials. For example, entering "sc" can match corresponding tags.
5. Automatic Refill: When fewer than 20 works are visible on the page, this feature can automatically request subsequent AO3 pages and retrieve works that meet your filtering criteria to fill the current list. Retrieved works are hidden on the original page to prevent duplicates.
6. Interface & Interaction: Includes a draggable floating launcher that can be hidden on work-reading pages. The tag selection interface uses pill-shaped tags. Supports Chinese and English, customizable colors (presets and HEX input), and saved panel positions.
7. Data Management: Import and export your blocklist for local backups and migration between devices.

⚙️ How It Works & Important Notes:

This extension runs only on pages containing work listings. All filtering and blocking are performed locally in your browser and do not modify AO3's native search conditions.

When Automatic Refill is enabled, the extension sends network requests to retrieve data from subsequent pages. A stable network connection is recommended.

⚠️ Supported Domains:

1. https://archiveofourown.org/
2. https://www.archiveofourown.org/

The extension works only on the official domains listed above. It does not run on third-party mirrors or reverse-proxy domains.

🔒 Privacy & Security:

All filtering keywords, blocklists, and settings are stored in your browser's local storage (LocalStorage). The extension does not collect or upload any personal data.
