Pynqに関する情報

https://www.acri.c.titech.ac.jp/wordpress/archives/29

pynq resource
-------------
* https://github.com/topics/pynq?o=desc&s=updated
* [pytorch](https://github.com/manoharvhr/PYNQ-Torch)

参考になりそうな実例/手順を書いたページ
--------------------------
* 自作PLをpythonから呼び出す  
  https://spend-carefree.hatenablog.com/entry/2020/10/26/234859 [2020/10/26]
* pynqで hdmi::X-serverを動かす時の 参考になりそうなページ
   1. https://www.slideshare.net/ciniml/pynquipynq
   2. https://bravo-fpga.blogspot.com/2016/12/zybo26-linux-simple-frame-buffer-x.html (zyboでの手順)
   3. データの転送量に注意が必要な件  
      http://d.ballade.jp/2019/12/hdmi-vncserver.html

my pynq z2
---------
* torchをビルド -- 3日ほどかかった

* その後 usb cameraのキャプチャが上手く行かないことが判明
   - 調べたら videoが configされていなかった ???

* 再度 sdカードを構築
   - torchビルドの結果を保存 ( `~/pytorch/.`, `/usr/local/lib/python3.6/dist-packages/torch/.`)
   - pynq z2 image書き直し  
     ⇒ usb cameraキャプチャ確認
   - torchビルド上書き
