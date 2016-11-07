# GMVAndroidProject

ここには仕様や実装手順等を書いていきます。

## issueとpull requestの書式
### issueの書式
以前までは`#00 hoge` → Githubが追加順に自動で番号を割り振るので`hoge`のみに変更

### pull requestの書式
`#00 hoge コミットメッセージ等`  
`#00`はGithubが自動で割り振った番号  
issue番号を指定することにより、どのissueに対してのpull requestなのかを明確化  

## 仕様
### ゲームの流れ
タイトル画面→(スタート画面)→ゲームメイン→ゲームオーバー画面→(終了画面)→終了 or タイトルに戻る

### プレイヤー
- ジャンプ
- アイテムを拾う
- 障害物に当たる
- 敵に当たるとゲームオーバー

### 敵
- プレイヤーを追いかける
- 障害物を壊す

### 障害物
- ランダム生成
- 画面端で破棄

### アイテム
- プレイヤーが拾える
- 拾ったときの効果→未定

## 機能追加の手順
### 四角形の座標指定
left, top, right, bottomの順番に指定

## gitの流れ
基本的な部分はgitの資料を参考に  
```
git pull  
git checkout -b ブランチ名  
(既存のブランチからpullしたい場合)git branch --set-upstream-to=origin/ブランチ名 ブランチ名
git merge master  
実装  
git add -A  
git commit -m "コミットメッセージ"  
git push origin ブランチ名  
```
コンフリクト等の問題が発生した場合はググったりgitに詳しい人に聞いて解決しよう  

## 画像の貼り方
以下のサイトを参考に  
[GithubのWikiで画像を使用する](http://qiita.com/hara_p/items/d8018e2d54bfb762a5d4)
```
git clone https://github.com/morivden/GMVProject.wiki.git
imageフォルダとかを作成して直下に貼りたい画像を追加してpush
パスの指定方法
images/hogehoge.png(プレビューで表示されない) もしくは
https://github.com/morivden/GMVProject/wiki/images/hogehoge.png(プレビューでも表示される)
```

## Activityのライフサイクル

Androidアプリにおいて、電話をかける、メールを送るなどの  
ユーザが操作できる画面を提供するには**Activity**を使用する。  
Activityとはユーザインタフェースの提供やイベント処理などの、  
ユーザとアプリケーション間のやりとりを仲介する構成要素である。  
Androidでは1画面に対して1つのActivityが対応づけられるため、  
ユーザが他のActivityを要求した場合、  
起動していたActivitは画面を新しいActivityに譲渡し、停止状態に入るか終了処理を行う。  

このようにユーザの要求に応じて、Activityが起動から終了まで  
状態を移行させていく流れをライフサイクルといい、  
状態移行時にはActivityクラスのメソッドが読み出される（図1）。  
それぞれのメソッドをオーバーライドし、その状態に移行したときにしたい処理を記述する。  
例えば、Activity A（以後 A）を起動した時、  
AはOnCreate()、OnStart()、OnResume()の順に呼び出す。  
また、Aが実行中であった時、Activity B（以後 B）が起動したとする。  
このとき、AはOnPause()を呼び出し、Aが画面から完全に消えたらOnStop()を呼び出す。  

<img src="https://github.com/morivden/GMVProject/wiki/images/Activity_Lifecycle.jpg" width="120%">
図1. Activityのライフサイクル

図1のそれぞれのメソッドが呼びされるタイミングを以下に記す。

- OnCreate()  : Activityの生成時に呼ばれる
- OnStart()   : Activityの表示が開始されたときに呼ばれる
- OnRestart() : 停止状態からの表示再開に遷移するときに呼ばれる
- OnResume()  : ユーザの操作受付を開始したときに呼ばれる
- OnPause()   : ユーザの操作受付を中断したときに呼ばれる
- OnStop()    : Activityの表示を中断したときに呼ばれる
- OnDestroy() : Activityが破棄されたときに呼ばれる

尚、図1では省略されてるメソッドもあるため、必要に応じて確認すること。
