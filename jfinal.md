> jfinal

#### JFinal ActiveRecord在非servlet环境中如何使用，例如在命令行程序中使用？

http://www.oschina.net/question/173052_59956

```java
C3p0Plugin c3p0Plugin = new C3p0Plugin("jdbc:mysql://127.0.0.1/wangxiaowang?characterEncoding=GBK&zeroDateTimeBehavior=convertToNull", "james", "mypass");
c3p0Plugin.start();
ActiveRecordPlugin arp = new ActiveRecordPlugin(c3p0Plugin);
arp.addMapping("article", Article.class);
arp.start();
List<Article> articleList = Article.dao.find("select * from article");
```