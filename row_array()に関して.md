## row_array()

row_array()を使うと、配列がネストになっているとき必要なarrayだけを返してくれる。

```
return $this->DEVLIN->get_where('bankbook_master_ad', array('bankbook_id' => $bankbook_id))->row_array();
```

何も指定しないと、先頭の0番目のarrayが返ってくる。また、引数に数字を入れるとそのindexのarrayを返す。

```
return $this->DEVLIN->get_where('bankbook_master_ad', array('bankbook_id' => $bankbook_id))->row_array(5);
```

arrayの中身を解体するときに、いちいちidexを指定したくないときとかに便利。

```
echo $result[0]['bankbook_id'];

```

見たいな展開をする必要はない。

```
echo $result['bankbook_id'];
```