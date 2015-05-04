GPVデータ
======

# GFS
`1°×1°` Global Forecast System

earthが使用

http://nomads.ncep.noaa.gov/


# GSM

`0.2°×0.25°` 全球数値予報モデル 20kmメッシュ

[GSM仕様](http://www.jmbsc.or.jp/hp/online/f-online0a.html)


# MSM

`0.05°×0.0625°` メソ数値予報モデル　5kmメッシュ

[MSM仕様](http://www.jmbsc.or.jp/hp/online/f-online0c.html)


## LFM
`0.02°×0.025°`　局地数値予報モデル　2kmメッシュ

[LFM仕様](http://www.jmbsc.or.jp/hp/online/f-online0g.html)

# データ入手先

+ http://database.rish.kyoto-u.ac.jp/arch/jmadata/data/gpv/original/
+ http://gpvjma.ccs.hpcc.jp/~gpvjma/


# GRIB2形式

[GRIB2 仕様書](http://www.wmo.int/pages/prog/www/WMOCodes/Guides/GRIB/GRIB2_062006.pdf)


# 変換ツール
[grib2json](https://github.com/cambecc/grib2json)

## 抽出
```
grib2json --names --data --fc 0 --fp 0 --fs 103 --fv 1.5 -c -o temp.json
grib2json --names --data --fc 3 --fp 0 --fs 1 -c -o pressure.json
grib2json --names --data --fc 2 --fp 2 --fs 103 --fv 10 -c -o wind_u.json
grib2json --names --data --fc 2 --fp 3 --fs 103 --fv 10 -c -o wind_v.json
```

## 形式
```
[
	{ 
		"header": {
			"centerName":"Japan Meteorological Agency - Tokyo (RSMC), ",
			"refTime":"2015-01-06T00:00:00.000Z",
			"parameterNumberName":"U-component_of_wind",
			"parameterUnit":"m.s-1",
			
			"nx":481,"ny":505,
			"lo1":120.0,"la1":47.6,
			"lo2":150.0,"la2":22.4,
			"dx":0.0625,"dy":0.05
			etc....
		},
		"data": [ ..... ]
	},
	
	...予報時間分ある
]
```