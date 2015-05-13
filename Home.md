WindMap
======
http://tattii.github.io/windmap/

[earth](http://earth.nullschool.net/)の高精細版を作る。


# 構成

GitHub Pages + Heroku

+ Front-end  React? + Leaflet + Stream
+ API  node.js
+ Data  Java + MongoDB

# 気象データGPV

[MSM](/tattii/windmap/wiki/msm)を使用。

+ 5kmメッシュ
+ 3時間ごとの更新
+ 1時間ごとの予報
+ 39時間先まで
+ 下層25hPaごとの気圧面(300m)


# 風可視化

https://github.com/tattii/stream
