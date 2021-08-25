# microSDスロットの使用方法(SOMのみ)
## 概要
システム稼働中にmicroSD/SDHCカードをスロットに挿入すると`/dev/mmcblk0`として認識される。  
自動でマウントはされないので、`mount /dev/mmcblk0 /media`などのコマンドを叩いて手動でマウントする必要がある。  
## ファイルシステム
動作確認したファイルシステムは、FAT/FAT32(Windowsによりフォーマット)。
EXT2/3/4は非対応。
## パフォーマンス
4種類のmicroSDカードでブロックサイズごとの転送スピードを測定。  
![microSD転送スピード](images/som-sdperf-result.png)  