Xilinx提供の OpenCLに沿った開発環境

memo
-----
* Vivadoを含む
* 現状 Linux版でしか フルサポートされていない らしい windowsでどこまでできるか？？？
* [Vitisを使った 具体的 開発手順](https://spend-carefree.hatenablog.com/entry/2020/10/26/234859)
   - [用語]
      * XSAファイル: (以前は bitstreamと呼んでいたものが中心) bitstream+hdw,tcl ∴ ハードウェア記述
   - [手順]
      1. Vivadoでハードウェアを作成
         * ...
         * export (以前なら bitstreamを生成していた)  
           → XSAファイルができる
      2. Vitis でプロジェクトを作成  
         この時 最初に 上の XSAファイルを読み込む
