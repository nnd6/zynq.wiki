Welcome to the zynqberry wiki!
##### Links: [ [FPGAの部屋][1] ] | [ [特電][2]([サポート掲示板][3]) ] | [ [PYNQ][4] ] | [ [[polyphony]] ] | [ [[vivado基本]]    ] | [ [[vitas基本]] ] | [ [[機械学習]] ]  

[1]:http://marsee101.blog19.fc2.com/
[2]:https://www.trenz.jp/tutorial/index.html
[3]:https://www.tokudenkairo.co.jp/login2/forum.php
[4]:http://www.pynq.io/board.html

http://www.iiaf/asfdsadf

★ ここのzynqの説明わかりやすい: https://www.acri.c.titech.ac.jp/wordpress/archives/8137

pynq_z2
=======
[[new page]]

[[Pynq]].local 
[[未整理]]

zynqberryを買ったが、Linuxからの連携のハードルが高い   
PYNQ(project)が動くとPython経由でプログラムでき楽らしい
ことが判ってきた  
ただ zynqberryではPYNQのイメージが見つけられなかった  
自分で構築はハードルが高い  
↑  
2021.01.07 更新
----------
Pynq on zynqberryの情報があった！  
https://forum.trenz-electronic.de/index.php?topic=1233.0  
以前調べたときから ほんの少し後…

2020.01.12
----------
Linuxのfpgaサポート情報: FPGA Region - https://qiita.com/ikwzm/items/7e90f0ca2165dbb9a577

---

PYNQ-Z1を検討
--------
Pynq-Z1: Soc() --
Arty Z7がハードウェア互換らしい
Pynq-Z2(raspberry piコネクタ搭載) も出た
  
#### [Pynq Getting Started](https://pynq.readthedocs.io/en/v2.0/getting_started.html)

CPU側との連携は PYNQ Overlays という仕組みを使う

Pythonコードを OSSのpolyphonyで HDL?化
CPU側で動くPythonから importすれば呼び出せる
-- カスタムpythonライブラリも作れるようだが 結局 PS-PLのインターフェースが壁？

### [PYNQについて調査中　 - Pythonを使ってFPGAでDeep Learningをしよう@nonbiri15](https://qiita.com/nonbiri15/items/dcb228f564c5d4944ea6)

##### Polyphonyのインストール
`pip install polyphony`
##### 例1 [PYNQ-Z1のOverlay読み込みとPythonからのFPGA PLの制御](http://todotani.cocolog-nifty.com/blog/2017/01/pynq-z1overlayp.html)
##### 例2 [PYNQ-Z1でカスタムIP作成してLEDチカ](https://qiita.com/kamotsuru/items/0a04bd696006880b4e68)
##### 例3 [FPGAでDeep Learningしてみる](https://qiita.com/ykshr/items/6c8cff881a200a781dc3)  
ありもののPL回路を使っているだけ

##### 使い方例 https://feynman.hatenablog.com/entry/2018/12/22/115738
```
import polyphony
```


購入: zynqberry
---------------
* zynq: SoC(fpga+Cortex A9(×2)) -- Xilinx Zynq-7010  
    pythonサポートフレームワークPYNQを提供  
    - zynq を搭載したボード
        * zynqberry[TE0726]: Trenz -- rasberry pi 互換
        * pynq-z1(2016-): Digilent -- python サポート充実

memo
---
* OCM: On Chip Memory
* SCU: Snooping control unit -- キャッシュ一貫性を維持
* ACP: Accelerator coherency port -- PL部上のeMMCとDRAM間のDMA転送でのキャッシュコヒーレンシを維持, PL-PSの高速データ転送のために使う
* SMC: Static Memory Controller 