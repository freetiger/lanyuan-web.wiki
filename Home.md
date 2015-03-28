Welcome to the lanyuan-web wiki!

1、文章查询接口（更多文章、最新文章等）
请求：
http://121.40.69.199:8080/lanyuan-web/querydata/getCommArticleList.html?data_type=&class_id=&max_article_id=&keyword=&page=&limit=
参数描述：
data_type：数据类型：more表示“更多文章”，其他值表示“最新文章”
class_id：文章栏目类别id，为空时表示所有的文章，多个栏目时用英文逗号分隔。
max_article_id：查询时返回手机端的一个文章id（当前数据库最大的id）,手机下次做查询要加入查询条件。后端每次返回数据都会返回，客户端下次查询时要更新该查询条件。
keyword：搜索关键字
page：当前页数。第一次访问（即获取最新文章）时页数为1，之后每次“获得更多文章”页数加一
limit：每页获取的数据数，不传时默认20

应答：
返回JSON格式数据
如下：
{"message":"","max_article_id":11073,"errorCode":1,
"commArticleList":[{"id":11073,"wxAccountNo":"baicaijialvxing","title":"旅行结婚:Las Vegas 拉斯维加斯 的 教堂婚礼","content":null,"publishTime":"2015-03-28 00:00:00","captureTime":"2015-03-28 10:30:29","sourceUrl":"http://mp.weixin.qq.com/s?__biz=MzA4MTEzMzYwMg==&mid=203921395&idx=1&sn=edade673b6a822e6c653935e02be4498&3rd=MzA3MDU4NTYzMw==&scene=6#rd","readNum":0,"goodNum":0,"picUrl":null},
		{"id":11058,"wxAccountNo":"dggujin",....................
		]
}