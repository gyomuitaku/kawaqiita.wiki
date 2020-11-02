##  [what]
- デプロイ用にサポートされているバージョンまで上げる（ruby）

## [why]
- 使用できないから

## [details]
- ruby 2.6.6をインストールする。
### 変更方法

rbenvをインストールして、
```
$ rbenv install 2.6.6 
$ rbenv global 2.6.6 
$ eval "$(rbenv init -)"

```

## [example]
-

## [what was difficult]
-　カレントディレクトリに.ruby-version、gemfileなどがあるとうまくいかないことがある

## [how to solved]
- 移動する