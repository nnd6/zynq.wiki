Pynqに関する情報

https://www.acri.c.titech.ac.jp/wordpress/archives/29

pynq resource
-------------
* https://github.com/topics/pynq?o=desc&s=updated
* [pytorch](https://github.com/manoharvhr/PYNQ-Torch)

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
