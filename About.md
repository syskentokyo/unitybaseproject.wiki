# 対象のバージョン

ver1.0.0

# メニュー
<img width="348" alt="スクリーンショット 2023-06-11 1 08 05" src="https://github.com/syskentokyo/unitybaseproject/assets/6370321/19dd2c48-8946-42c5-9efc-4f026bb7dc6d">
<img width="373" alt="スクリーンショット 2023-06-11 1 07 48" src="https://github.com/syskentokyo/unitybaseproject/assets/6370321/d44945f7-82f7-42ef-90ab-d3b9575881fd">




# 機能概要

* ワンクリックによる自動設定
  * デフォルトパッケージインポート
  * フォルダの作成
  * Gitの設定
  * Unityプロジェクト設定
  * Unityのレイヤー追加

# 各機能説明

## デフォルトパッケージインポート

* 2dsprite , AndroidLogcatをインポートします
  * 設定ファイル(BaseSetupConfig)に書かれているものが対象です

## フォルダの作成

* Assetsのサブフォルダにいくつかフォルダを作成します
  * 設定ファイル(BaseSetupConfig)に書かれているものが対象です

## Gitの設定

* GitLFSやGitIgnoreの設定などを行います
  * 設定ファイル(GitSetupConfig)に書かれているものが対象です

## Unityプロジェクト設定


* 各プラットフォームごとに、UnityProjectの設定を変更します。
  * アプリIDの変更
    * ベースのIDで上書き
    * ベースID＋".app"＋ 日時で上書き
  * アプリ名変更
  * 会社名変更
  * アプリバージョン上書き
  * グラフィック設定変更
  * カメラなどの権限許諾メッセージ変更
  * アーキテクチャ変更
  * サポートOSバージョン変更
  * GameObject複製時の名前規則変更
  * 画像などのインポート時のスレッド数変更


* 設定ファイル(UnityProjectSetupConfig)に書かれているものが対象です


## Unityのレイヤー追加

* すべてのレイヤーを定義
* CommonLayer.csにレイヤー定義


# 設定ファイル

<img width="473" alt="スクリーンショット 2023-06-11 2 00 45" src="https://github.com/syskentokyo/unitybaseproject/assets/6370321/28c7c012-ca72-46be-b986-99a0dbde85de">
<img width="729" alt="スクリーンショット 2023-06-11 4 03 33" src="https://github.com/syskentokyo/unitybaseproject/assets/6370321/c1d97edd-029e-495a-9412-dab655d700ce">


# 使い方

1. Unityパッケージインポート
2. SetupWindowのinitボタンを押す

* 手動でウィンドウ開くには、SyskenTLib > BaseProject > SetupWindow 





