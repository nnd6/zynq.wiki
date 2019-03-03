Welcome to the zynqberry wiki!

雑多な事柄
====
LinuxからPLへビットストリームを書き込む
------------------------------------
FPGAをLinuxからコンフィグするxdevcfgの使い方  
     http://nahitafu.cocolog-nifty.com/nahitafu/2018/01/index.html  
#### 基本形
```
cat ビットファイル > /dev/xdevcfg
```

但し… `バイトオーダーをスワップしなければならない(?)らしく、単純にbitファイルをcatで流し込んでもうまくいかないようです。`
