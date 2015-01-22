redmine_custom_notification

# 仕様検討中

* あるチケットの任意のフィールドを選択してメール本文に埋め込める
* 任意のフィールドはカスタムフィールドも対象とする
* 選択したフィールドにはラベル名を付けることができる
* 選択したフィールドの順序を入れ替えられる
* 設定はトラッカー別にする
* メールのあて先別にテンプレートを設定する
* メールの宛先はTo/Cc/Bccが設定できる
* メールのSubjectに任意のフィールドを埋め込める（とりあえず１フィールドのみ）
* 本プラグインの機能はロールと紐づき利用可能なロール制御ができる

## メールイメージ

```
To: test@example.com
Cc: carbon-copy@example.com
Subject: Redmine ticket (Issue_number_1)

Your issue is here! Please update or solve the issue.

<Date&Time>      2015/1/10 11:00 UTC
<Program Name>   Sample Prog.
<Source Name>    sample.rb
<Charge>　　　　　Takashi T
<Tel>            012-345-678-90
<Memo>           Error occurred when sample progress...
                 Please check the sample function.

Thanks for your report.
```

aaa
aa
aa
