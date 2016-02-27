データ更新
=====

# Heroku Scheduler

PX Hourly :20

60〜80秒で処理

# データ

気象庁データ - 生存圏データベース  
http://database.rish.kyoto-u.ac.jp/arch/jmadata/gpv-original.html

# 更新時間

3h毎

## 気象業務支援センターからの配信
```
（００，０６，１２，１８ＵＴＣ）初期時刻＋２時間１０分頃
（０３，０９，１５，２１ＵＴＣ）初期時刻＋２時間３０分頃
```

## 生存圏データベースでの更新

|初期時刻(UTC)| |
|:-----|:----|
|00    |11:17|
|03    |14:17|
|06    |17:17|
|09    |20:17|
|12    |23:17|
|15    |02:17|
|18    |05:17|
|21    |08:17|

→ 2時間17分 + 3時間後


```
Z__C_RJTD_20150503000000_MSM_GPV_Rjp_L-pall_FH00-15_grib2.bin	03-May-2015 11:16	48M	 
Z__C_RJTD_20150503000000_MSM_GPV_Rjp_L-pall_FH18-33_grib2.bin	03-May-2015 11:17	48M	 
Z__C_RJTD_20150503000000_MSM_GPV_Rjp_L-pall_FH36-39_grib2.bin	03-May-2015 11:17	16M	 
Z__C_RJTD_20150503000000_MSM_GPV_Rjp_Lsurf_FH00-15_grib2.bin	03-May-2015 11:16	61M	 
Z__C_RJTD_20150503000000_MSM_GPV_Rjp_Lsurf_FH16-33_grib2.bin	03-May-2015 11:16	69M	 
Z__C_RJTD_20150503000000_MSM_GPV_Rjp_Lsurf_FH34-39_grib2.bin	03-May-2015 11:17	23M	 
```