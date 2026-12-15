# StatusHUD

デスクトップにTODOと期限を表示するアプリです。予定日を編集したり、期限が近いTODOを黄色で表示したりできます。

## ダウンロード

[最新版のダウンロードページ](https://github.com/klmn4117/status-hud-releases/releases/latest)から、使っているパソコンに合うZIPを選んでください。Pythonのインストールは不要です。

| 環境 | ダウンロードするZIP | 展開後に開くもの |
| --- | --- | --- |
| Windows（64ビット、x64） | `StatusHUD-v1.0.0-windows-x64.zip` | `StatusHUD.exe` |
| Mac（Appleシリコン） | `StatusHUD-v1.0.0-macos-arm64.zip` | `StatusHUD.app` |
| Mac（Intel） | `StatusHUD-v1.0.0-macos-x64.zip` | `StatusHUD.app` |

Windowsでは、展開したフォルダから実行してください。Macの種類はAppleメニューの「このMacについて」で確認できます。

現在のMac版はAppleの公証を受けていません。Windows版はAuthenticode署名なしで配布しています。

## 使い方

- HUDを表示・非表示にする既定のショートカットは、Windowsで `Ctrl + Alt + H`、Macで `Command + Control + H` です。
- Configの「期限警告」で、期限まで何日になったら黄色で表示するかを設定できます。
- 予定日の月・日は1桁でも入力できます。年を空欄にすると、その月日が本日より後に最初に来る年を補います。

アプリと同梱ライブラリのライセンス表記は、各ZIPの `Licenses` にあります。
