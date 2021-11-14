# Repositories
三人麻雀用AI、および、開発環境のリポジトリ
--

## wahaha
### Overview
Mahjong AI for 3-player rule.
 

--

## mjai

### Overview
三人麻雀ルールに対応したmjaiサーバ。
- [yuugata/mjai:3p](https://github.com/yuugata/mjai/tree/3p)

### Policy
- 雀魂と同じルールとする
- 四人麻雀用のロジックは消去する(コードを簡潔にするため)

### TODO
- [x] 三人打ち
- [x] 2-8萬を消去
- [x] 抜きドラ動作(北)
- [x] 抜きドラ役
- [ ] 1萬の次牌を9萬にする(https://github.com/yuugata/mjai/blob/3p/lib/mjai/pai.rb#L150)
- [ ] 点数計算(現状、ツモアガリしたときに和了者の点数が4人麻雀と同じ点数加算されてしまう)
- [ ] 抜きドラ後のツモを嶺上判定させる(https://github.com/yuugata/mjai/blob/master/lib/mjai/player.rb#L116)

--
## mjlegal
### Overview
三人麻雀の合法手生成。将来的には四人麻雀にも対応したい。
- [yuugata/mjlegal](https://github.com/yuugata/mjlegal)
