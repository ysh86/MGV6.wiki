基本
------------------------------------------------------
### specs
http://121ware.com/product/mobilegear/mgvitamin/age/mp_mk.html

`C:\(SYSTEM\)unikbrom.rev` タイムスタンプより
```
MC-K1: 6月版
```

* TODO
    * 消費電力抑えたいのでクロックを下げたいところ


### ストレージ
CHS 500MB の壁、BIOS じゃなければ超えられる。
そして CF は基本 CHS/LBA 両サポートだから、32bit 側なら余裕のはず。
2パーティションもいけるだろう。

空っぽにして、実機で初期化したら、とりあえず 500MB は認識した。

が、VM で IDE としてマウントして FreeDOS をインストールしたら FAT 壊れた。
MG 初期化直後の MBR は問題ない。
Win10 側で FDOS ファイルをコピーしたら成功。これで回避。

* TODO
    * 5V/3.3V はどっちだろうか？


### UNIEXIT
* TODO
    * 一番簡単な構築方法をまとめる。
    * RAMDISK はぶっ壊しそうだから、CF に登録するのが良さそう。


### カードブート
とりあえずなくても W-SHIFT で何とかなる。
かつ、そのほうが電源周りのドライバが安心。
カードブートだとドライバを整備しないと、電源すら切れないとか。

* TODO
    * `carb on` 試してない。ストレージが安定したら試す。


### 通信
CF 経由だと抜き差しでコネクタに負担がかかるのと、そもそも面倒。どうするか？

* TODO
    * 3.5mm jack つけて UART するのが一番簡単かつ安いけど、遅い。


### main memory
* 1MB はある。当たり前だけど。
    * 64(EMS page0-3) + 36 + 64 = 164KB は空いている。
    * 640 + 164 = 804KB 程度
* XMS はどれだけあるのか？
* ユーザースペース 公称
    * K1: 約650KB
    * 以降: 約2MB
    * 最後: 約6MB

以下 () 内は予想
* K1:   2MB = 1MB + 1MB(RAMDISK 816KB + XMS/EMS 208KB/13page)
* 以降: 4MB = 1MB + 3MB(RANDISK 2.4MB? + XMS/EMS 608KB/38page)?
* 最後: 8MB = 1MB + 7MB(RANDISK 6MB + XMS/EMS 1MB)?

#### MK12 chips
* NEC 23C32000L GY (32M-BIT MASK-PROGRAMMABLE ROM)x2 = 4MBx2
* Intel E28F016SA (16M-BIT Flash)x2 = 2MBx2
* NEC D42S16165LG5 ???
* ATMEL AT27BV010 1Mb (128-Kbit x 8) One Ttime Programmable EPROM = 128KB
* ROCKWELL L39/U-AT L3903-67 ???
* ROCKWELL RC144DPG R66646-33 ???

#### EMM386
https://www.glamenv-septzen.net/view/632
* X=A000-AFFF: 64KB 禁止
* (B000-BFFF: 64KB graphics?)
* P0=C000: 16KB EMS page0 実メモリとして使えるだろう
* P1=C400: 16KB EMS page1 実メモリとして使えるだろう
* P2=C800: 16KB EMS page2 実メモリとして使えるだろう
* P3=CC00: 16KB EMS page3 実メモリとして使えるだろう
* X=D000-D3FF: 16KB 禁止
* RAM=D400-DCFF: 36KB おそらく I= と同じ意味
* X=DD00-DFFF: 12KB 禁止
* RAM=E000-EFFF: 64KB おそらく I= と同じ意味
* (F000-FFFF: 64KB ROM BIOS)
#### RAMDISK はどう実現しているのか？
XRDISK -X:256
XMS から 256KB 確保という意味。
残りの XMS は、標準では全部 EMS に割り当てている。
#### drive
* A: CF
* B: (N/A)
* C: ROM
* D: RAMDISK (UNISHELL.DBG) 816KB おそらく圧縮ドライブ
* J: ??? 書けてしまうが？

### 開発環境構築
* OW on DOS でやりたいが、可能か？
    * エディタも全て OW 任せ。
* git がない。どうしよう...
* キーボード配列はどうなるのか？
* コンソール デフォルトだと 40x20 で狭すぎる