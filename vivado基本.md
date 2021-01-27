GitHub https://github.com/Xilinx/PYNQ

必要なファイル: board_file : 
              preset file: *.tcl -- pynq-z2用 TULの \[ [pynq-z2ページ][1] \] から  download>>'[ [Master XDC][2] ]' 
              制限ファイル: *.xdc -- 同上

preset file -- *.tclファイルについて
-----------
zynq IPに ボード(z2)固有の値をセットしている*ようだ*

#### *.tclファイルについて
IPを作成/編集する手順を記述したスクリプト。
ボードには依存しない (ボード固有の HWに関する記述が無ければ)
Vivadoのバージョンで記述形式が変わっているらしく Vivadoのバージョンに依存。(エクスポートした場合 スクリプトの頭にバージョンが入るらしい)

#### *.xdcについて
ボードのポートと 設計したIPの部品？ (すなわちプログラムで使うシンボル) の結びつけを記載する。
記述に過不足があってはいけない。(∴ pynq-z2用にダウンロードしたものはすべての部品に関して記載があるので 回路で使っていないものはコメントアウトする必要がある)


これまでに試してなかった

* [tutrial](https://discuss.pynq.io/t/tutorial-creating-a-hardware-design-for-pynq/145)ページ (2021/1/22)
* [PYNQ-Z2で自作高位合成IPで音声処理をするまで | kamiyaowl](http://kamiya.tech/blog/pynq-dsp/)
* https://www.fpgadeveloper.com/2018/03/how-to-accelerate-a-python-function-with-pynq.html/
* https://pynq.readthedocs.io/en/v2.1/overlay_design_methodology/overlay_tutorial.html
* https://www.hackster.io/news/pynq-edition-creating-custom-overlays-8543f45eccb1

pynqでpytorch

* https://www.researchgate.net/publication/337030249_PYNQ-Torch_a_framework_to_develop_PyTorch_accelerators_on_the_PYNQ_platform
   - https://drive.google.com/drive/u/0/folders/0B708qNHgbM3MWGFGT2w0ZXhtWm8
 
[1]:https://www.tul.com.tw/ProductsPYNQ-Z2.html
[2]:https://d2m32eurp10079.cloudfront.net/Download/pynq-z2_v1.0.xdc.zip
