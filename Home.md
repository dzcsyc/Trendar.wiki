1.获取潮流元素

url:/api/in/

方法：GET

返回值：[
         {
           "name":元素名称(String),
           "rank":分值(float)
         },
         {},
         {},
         ……
       ]

示例：
http://127.0.0.1:8000/api/in/

``````
[
   {
    "name": "外套",
    "rank": 1
  },
  {
    "name": "羊毛皮",
    "rank": 0.9794435292236969
  },
  {
    "name": "编织",
    "rank": 0.9781048340749982
  },
  ……
]
``````

2.获取各情感分段评论数量

url:/api/sentiment/

方法：GET

返回值：[
         {
           "number":数量(Int)
         },
         {},
         {},
         ……(一共十个，对应0-0.1,0.1-0.2……0.9-1)
       ]

示例：
http://127.0.0.1:8000/api/sentiment

``````
[
  {
    "number": 22
  },
  {
    "number": 8
  },
  {
    "number": 13
  },
  {
    "number": 9
  },
  {
    "number": 12
  },
  {
    "number": 33
  },
  {
    "number": 35
  },
  {
    "number": 36
  },
  {
    "number": 69
  },
  {
    "number": 263
  }
]
``````

3.获取差评数据

url:/api/negative/

方法：GET

返回值：[
         {
          "typeof": 差评分类(String),
          "score": 情感分值(float),
          "content": 评论内容(String)
         },
         {},
         {},
         ……
       ]

示例：
http://127.0.0.1:8000/api/negative/

``````
[
  {
    "typeof": "包装",
    "score": 0.02984594550156261,
    "content": "刚刚打开包装，味道真心有点大，刺鼻，其他的改可以！\n"
  },
  {
    "typeof": "有味道",
    "score": 0.02984594550156261,
    "content": "刚刚打开包装，味道真心有点大，刺鼻，其他的改可以！\n"
  },
  {
    "typeof": "物流",
    "score": 0.012332916659146376,
    "content": "鞋还可以，物流太差劲。一个小时的路程四天都不到货。\n"
  },
  ……
]
``````
4.获取某一差评类型的原始评论

url:/api/resource/para

方法：GET

参数: para:差评类型(String)

返回值：[
         {
           "content":原始评论(String)
         },
         {},
         {},
         ……
       ]

示例：
http://127.0.0.1:8000/api/resource/掉毛

``````
[
  {
    "content": "挺好的，就是鞋子有一股纸盒味，不掉毛，买了两双\n"
  },
  {
    "content": "掉毛，好看，\n"
  },
  {
    "content": "掉毛掉的严重  里面的毛也没有那么厚  怕卷起来毛越来越少  童话里都是骗人的\n"
  },
  ……
]
``````