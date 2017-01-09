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

``````[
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

``````[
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