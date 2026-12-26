---
url: /blog/posts/update-your-cnki-translator.md
---

# 「知网」转换器现完全由中文社区维护

2026 年 11 月 25 日，Zotero 官方正式停止了对 CNKI 转换器（translator）的维护支持，现该转换器由中文社区维护 \[^1]。

::: details 转换器是什么？

Zotero 中的转换器（Translator）是一种用于识别、抓取和解析网页或数据库文献信息的程序，能够将不同网站的数据转换为 Zotero 可识别的文献条目格式。它使 Zotero 能够从各类学术数据库、图书馆目录和普通网页中自动提取题名、作者、摘要、DOI 等信息，并保存为文献条目或附件。

在浏览器浏览知网网页时，点击浏览器扩展 Zotero Connector 图标，将该页面对应的文献存入 Zotero 文库这个过程，实际上就是调用转换器的过程。

:::

中文用户需要从 [l0o0/translators\_CN](https://github.com/l0o0/translators_CN) 更新转换器以继续获取对「知网」的抓取支持。

在此之前，官方团队已就此事与中文社区团队有过交流，中文社区也已经为此提前进行了适配。因此，正常来说，安装了「茉莉花」插件的大部分用户都**无需进一步操作**，茉莉花插件会为你自动更新该转换器。

如果您仍无法正常抓取知网的页面，请参阅 [抓取文献条目信息的常见问题：更新抓取文献信息的转换器](/user-guide/faqs/update-translators#更新抓取文献信息的转换器) 以手动更新转换器。

感谢 Zotero 官方团队和 Zotero 中文社区成员及贡献者长期以来的维护支持。

\[^1]: [`Delete CNKI.js` - `github.com/zotero/translators`](https://github.com/zotero/translators/commit/b8ffbf0fae5f4017ecf6250b95072e25ca7f6d5d)
