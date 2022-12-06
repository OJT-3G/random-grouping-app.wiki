## 機能
### MVP
* グループ数の指定とエラー表示 (PR[#12](https://github.com/OJT-3G/random-grouping-app/pull/12) )
* グループ分け結果を表示する(グループ数とグループ分けに制約あり) (PR[#14](https://github.com/OJT-3G/random-grouping-app/pull/14) )
* 指定されたグループ数でランダムなグループ分け結果を表示した (PR[#24](https://github.com/OJT-3G/random-grouping-app/pull/24) )
* エラーメッセージが曖昧なので入力値を限定し、入力値によって表示されるメッセージを変更した(PR[#26](https://github.com/OJT-3G/random-grouping-app/pull/26) )
* メンバーの一覧表示(PR[#29](https://github.com/OJT-3G/random-grouping-app/pull/29) )
ここから未実装
* メンバーの追加
* メンバーの削除
* メンバーリストの保存方法の調査
* メンバーリストの保存

### MVP実装後の追加機能
* 検討中

## UI
POと整合したMVP実装までのアプリのUIは以下の画像の通りです。
使用モバイルはPCで、ブラウザはChromeです。

<img width="362" alt="スクリーンショット 2022-11-21 111855" src="https://user-images.githubusercontent.com/110072048/202946731-5a7a0cd9-0e7b-497f-bb91-ec4766e25e43.png">

MVPの実装後は以下のissueの通りにアプリのUIを変更します。
*  メンバー一覧とグループ分け結果を横並びにする
* グループ数を指定しない時にエラーメッセージが表示されるとズレるのを直す
* 表示される文字サイズを調整する
* グループ数にメンバー数より多い数を指定したとき、グループ分け結果を非表示にする

