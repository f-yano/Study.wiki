### 

* mysqlにつなげたあと -e をつけると以下実行を行ってくれる。シェルスクリプトなどに記述する時便利。

```
$ mysql -u user_name -pxxxxxx -e “SQL文;SQL文;SQL文”
```

以下の形でも可
```
$ echo “SQL文;” | mysql -u user_name -pxxxxxx
```

* SQL文をファイルに記述しておいて読み込ませる方法。

```
$ mysql -u user_name -pxxxxxx < file_name
```

* 出力が大量になる場合に、ページングさせて表示。

```
$ mysql < file_name | less
```

* 結果をファイルに保存したかったら、普通にリダイレクトできる。

```
$ mysql -u user_name -pxxxxxx -e “SQL文;” > outfile
```

```
$ mysql < file_name >> outfile
```

参考：
http://open-groove.net/mysql/shell-and-mysql/