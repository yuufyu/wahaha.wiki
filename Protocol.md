# Overview
This section describes the additional protocol for 3-player mahjong.  
The basic protocol for mjai, please refer to [here](https://gimite.net/pukiwiki/index.php?Mjai%20%E9%BA%BB%E9%9B%80AI%E5%AF%BE%E6%88%A6%E3%82%B5%E3%83%BC%E3%83%90).

# Nukidora(抜きドラ)
(<-) Server to Client,    (->) Client to Server

```
<-	{"type":"tsumo","actor":0,"pai":"C"}
->	{"type":"nukidora","actor":0,"pai":"N"}
<-	{"type":"nukidora","actor":0,"pai":"N"}
->	{"type":"none"}
<-	{"type":"tsumo","actor":0,"pai":"E"}
->	{"type":"dahai","actor":0,"pai":"E","tsumogiri":true}
<-	{"type":"dahai","actor":0,"pai":"E","tsumogiri":true}
->	{"type":"none"}
```