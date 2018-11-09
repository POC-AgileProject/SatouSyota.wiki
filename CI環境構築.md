# 概要

開発環境のCI/CD環境構築について、memo的に使います

# メモ

- プロジェクト名
poc-firebase-test

- サービスアカウント名
firebase-circleci


- 役割
プロジェクトオーナー

- サービスアカウントID
firebase-circleci

→作成後秘密鍵ができた

3つのCloudAPIをダッシュボードから有効か
→何ヤッケ？？

秘密鍵をbase64でエンコ
→circleciの環境変数（environmentvariables）に入れる

config.yml作る
→gcloud コマンドのプロジェクト名を合わせる必要あり（poc-firebase-test）


firebase
→設定→ユーザーと権限に秘密鍵のメアドを登録
なんか勝手にユーザー追加される
IAMに入る

一回落ちた
→別のプロジェクトを、それぞれfirebaseとGoogleCloudAPIで使ってたらしい

→なんか変な別のプロジェクトを入れ子で使ってた

androidstudioからfirebaseに認証と通した

This app is already connected to a project "POC-firebase-test".
Click "Sync" to update the configuration information.
Additional information:
Package Name: "rd.slcs.co.jp.showtabi"


