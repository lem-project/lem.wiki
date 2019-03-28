# How to hack on lem itself

FIXME: English translation

主に二つの方法があります。
* エディタに直接変更を反映する
* lem上でサーバを起動し、別のlemやemacsのslimeから接続する

一つ目の方法はただlemを起動後、ファイルを開き,編集し,式を評価するだけで出来ます。
今編集に使っているエディタプロセスと反映されるプロセスが同じなので、壊れた場合に影響するプロセスが編集に使っているエディタである点に注意が必要です。

二つ目の方法は次のやり方で始められます。
プロセスが二つにわかれているのでlemを壊した場合も安全に編集できます。

## lem上でswankサーバを起動
```
M-x start-lisp-repl
CL-USER> (swank:create-server :dont-close t)
```

## emacsや別に起動したlemから接続する
```
M-x slime-connect
```

#### Notes

I (@svetlyak40wt) found, that when you do `M-x start-lisp-repl`, then you can just browse Lem's sources, and hit `C-c C-c` on any definition, to change your Lem's behaviour. No need to start a Swank server and to connect it from the separate Emacs.