Welcome to the ESP32_OLED_webradio wiki!

* https://github.com/MrBuddyCasino/ESP32_MP3_Decoder　- original
* https://github.com/kodera2t/ESP32_OLED_webradio - add OLED

2017.06.14 - MrBuddyCasino さんが pls 形式の playlist に対応していますが、これは pls 形式の情報を返す URL に対応しているのではなく、ローカルのデータとしての playlist です。

私の使っている ESP32 ボードでは "BOOT" ボタンで停止するとリセットがかかってしまうこともあり、局の切替時にソフトウェアリセットを入れています。component/control.c で BOOT ボタンの GPIO0 を指定している箇所を別のポートにすれば大丈夫かも知れません。