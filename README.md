# StatusHUD v1.0.0

デスクトップにTODOと期限を表示するアプリです。Configの「期限警告」で、期限が近いTODOを黄色にできます。予定日の月・日は1桁でも入力でき、年を空欄にすると、その月日が本日より後に最初に来る年を補います。

## ダウンロード

| 環境 | v1.0.0の直接ダウンロード | 配布ブランチ |
| --- | --- | --- |
| Windows（x64） | [Windows版 ZIP](https://raw.githubusercontent.com/klmn4117/status-hud-releases/refs/tags/v1.0.0-windows/StatusHUD-v1.0.0-windows-x64.zip) | [windows](https://github.com/klmn4117/status-hud-releases/tree/windows) |
| Mac（Appleシリコン） | [Appleシリコン版 ZIP](https://raw.githubusercontent.com/klmn4117/status-hud-releases/refs/tags/v1.0.0-macos/StatusHUD-v1.0.0-macos-arm64.zip) | [macos](https://github.com/klmn4117/status-hud-releases/tree/macos) |
| Mac（Intel） | [Intel版 ZIP](https://raw.githubusercontent.com/klmn4117/status-hud-releases/refs/tags/v1.0.0-macos/StatusHUD-v1.0.0-macos-x64.zip) | [macos](https://github.com/klmn4117/status-hud-releases/tree/macos) |

対応するZIPを展開し、Windowsでは `StatusHUD.exe`、Macでは `StatusHUD.app` を開いてください。Pythonのインストールは不要です。Macの種類はAppleメニューの「このMacについて」で確認できます。

配布ブランチの **Code → Download ZIP** でも、そのブランチのファイルだけをまとめて取得できます。展開した中に配布用ZIPが入っています。

## 起動とショートカット

- Windowsでは、展開したフォルダから実行してください。既定の表示切り替えは `Ctrl + Alt + H` です。
- Macの既定の表示切り替えは `Command + Control + H` です。
- Mac版はAppleの公証を受けていません。Windows版はAuthenticode署名なしで配布しています。

アプリと同梱ライブラリのライセンス表記は、各ZIPの `Licenses` にあります。
