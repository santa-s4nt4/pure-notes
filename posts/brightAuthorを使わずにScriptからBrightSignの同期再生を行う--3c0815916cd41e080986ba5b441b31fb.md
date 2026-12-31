# brightAuthorを使わずにScriptからBrightSignの同期再生を行う
## tag
[technique]

[肉の上を粘菌は通った](%E8%82%89%E3%81%AE%E4%B8%8A%E3%82%92%E7%B2%98%E8%8F%8C%E3%81%AF%E9%80%9A%E3%81%A3%E3%81%9F--479c9ff5720d49a7f282360b88a485f9.md)の設営中に[理智さん](https://newclear.jp/)から教えてもらったBrightSignの方法をここに記す。
- ちなみに作品でもガッツリこの方法で7つの映像を動機再生した。

原典はここ。
- [https://zachpoff.com/software/brightsign-video-sync-scripts/](https://zachpoff.com/software/brightsign-video-sync-scripts/)

原典を見てもらったほうが早いんだけど、[原典の中に記載されているScriptのダウンロードリンク](https://zachpoff.com/wp-content/uploads/software/BrightSign-Ethernet-Sync-Scripts-ZLP-2019-04-05.zip)からScriptを落としてきて、中身をみる。
Master/とClient N/で別れていて、基本的にはIPアドレスをScriptの中で書き換えればループで同期される。
Masterは以下のコードブロックのところが重要で、nc.SetIP4Address()の中身をMasterにするBrightSignのものに設定する。
brightsign_script

```
'---- Setting Manual IP address ---
nc = CreateObject("roNetworkConfiguration", 0)
nc.SetIP4Address("192.168.1.10")
nc.SetIP4Netmask("255.255.255.0")
nc.SetIP4Broadcast("192.168.1.255")
nc.SetIP4Gateway("192.168.1.1")
nc.Apply()
```

Clientは単純にClientIPにIPアドレスを書き込むだけ。
brightsign_script

```
ClientIP = "192.168.1.12"
```

最後に、BrightSignに挿入するSDカードにscripと動画を1つずつ格納してClientから電源を入れて、最後にMasterの電源をいれると同期再生が始まる。超簡単。

その他、オーディオのボリューム、動画ファイルの形式などイジれるところもあるのでScriptを見てほしい。
