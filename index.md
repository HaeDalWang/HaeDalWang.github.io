---
---
클라우드 엔지니어. 해보고 알게 된 것을 작게 적어 둡니다.

## 글

{% for post in site.posts %}- {{ post.date | date: "%Y-%m-%d" }} [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
