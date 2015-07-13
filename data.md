Data
=======

# MongoDB

MongoLab Free 496MB * ??


# データ量

地上面 1要素 4MB * 40h = 160MB * 11要素 = 1760MB

気圧面 1要素 1MB * 14h =  14MB * 92要素 = 1288MB  
      (6要素 * 12面 + 5要素 * 4面 = 92要素)

すべて格納すれば3GB!

# データ構造

1 document = 1 row

collection: surface_wind_u

```
{ t:0, r:501, d:[...] }
```

+ t: forecast time
+ r: row
+ d: values


## header

```
{ t:-1, nx, ny, dx, dy, la1, lo1 }
```


# 参考

## Weather Channel

MongoDBを使っている

https://www.mongodb.com/customers/weather-channel?_ga=1.39414371.1563089233.1418901145
> “As we work with our user base to figure out killer features, rapid innovation cycles with MongoDB are a real benefit.”
>
> \- Luke Kolin, vice president of architecture at The Weather Channel

## MongoDB Blog: Weather of the Century

MongoDBでのBigDataの扱い

https://www.mongodb.com/blog/post/weather-century-part-1

