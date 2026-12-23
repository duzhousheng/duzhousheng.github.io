---
layout: default
---

一些日常记录，一些阅读与思考。

这里不追求更新频率，也不追求被多少人看见。只是想给日常的感受、偶然的念头和持续的思考，留一个可以安放的地方。

---

## 最近写下的文字

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) · {{ post.date | date: "%Y年%m月%d日" }}
{% endfor %}

---

*独坐书生 · 始于 2026*
