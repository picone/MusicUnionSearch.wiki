# QQ音乐API

> 本文档仅用于个人研究，请勿用于商业或违法用途。

## 搜索音乐

获取搜索结果：

- url: http://soso.music.qq.com/fcgi-bin/client_search_cp
- query:
  - format: json
  - t: 0
  - inCharset: utf-8
  - outCharset: utf-8
  - qqmusic_ver: 50500
  - ct: 6
  - catZhida: 1
  - p: 1
  - n: 30
  - w: 周杰伦
  - flag_qc: 1
  - remoteplace: txt.mac.search
  - new_json: 1
  - lossless: 0
  - aggr: 0
  - cr: 1
  - sem: 0

## 获取音乐播放地址

获取vkey：

- url: https://c.y.qq.com/base/fcgi-bin/fcg_music_express_mobile3.fcg
- query:
  - format: json
  - cid: 205361747
  - platform: yqq
  - uin: 0
  - needNewCode: 0
  - songmid: 000ZXZoq38Yuu4

    搜索结果得到的mid

  - filename: C400000ZXZoq38Yuu4.m4a

    "C400" + mid + ".m4a"

  - guid: 7711883848

    随机10位数字

获取的vkey需要拼接得到播放地址：

- url: http://isure.stream.qqmusic.qq.com/${filename}
- query:
  - vkey: 上面得到的vkey
  - guid: 上面的guid
  - uin: 7711883848

    随机10位数字

  - fromtag: 151