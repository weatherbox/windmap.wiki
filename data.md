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