目前以 crontab 的方式，在 server 上寫 shell script 定期 curl Airtable 然後 push 到這個 repo。

踩過的洞：

 - 要認清楚連到哪一台機器，要連到 google cloud instance 而不是 google cloud project，後者並不歸使用者使用，會定期被系統清空。
![Connect via SSH](https://raw.githubusercontent.com/watchout-tw/ask.watchout.tw/gh-pages/asset/wiki/crontab-setting-ssh.png)
 - 由於 crontab 沒有寫 Error log，linux 的路徑設錯的話會完全不執行，但也看不到原因。 