# USkey4JIS：日本語キーボード設定の Windows で US 配列（英語配列）キーボードを刻印どおりに使う無料ツール

**US 配列のキーボードを、刻印どおりに。**

日本語版 Windows で US 配列（英語配列）のキーボードを使うと、Shift+2 で `"` が出るなど、記号がキーの刻印とずれてしまいます。USkey4JIS は、このずれを解消する無料のキー配列変換ツールです。

Windows のキーボード設定を日本語（106/109 キー）のままにして、US 配列のキーボードで刻印どおりの記号を入力できるようにする、タスクトレイ常駐アプリです。Shift+2 で `@`、Shift+; で `:`、`[` `]` や `'` もキーに書かれたとおりに入力できます。

ノート PC の内蔵キーボード（JIS）と外付けの US キーボードを両方使うときは、US キーボードから打ったキーだけを変換できます。Windows の設定を切り替える必要はありません。

[English](#english)

![USkey4JIS のキーテスター：US キーボードで押したキーと、刻印どおりに入力されるかをその場で確かめられます](docs/images/ja-keytester.png)

## ダウンロード

### Microsoft Store 版（おすすめ）

<a href="https://apps.microsoft.com/detail/9NH1DS2WTQ1C?hl=ja-jp&gl=JP&ocid=pdpshare"><img src="https://get.microsoft.com/images/ja%20dark.svg" alt="Microsoft Store から入手" width="200"></a>

- 無料です。インストールも更新も自動で、署名の警告は出ません。
- 管理者として実行しているアプリでは変換されません。必要な場合は、下の zip 版をお使いください。

### zip 版（インストール不要）

**[最新版をダウンロード（Releases）](https://github.com/KeyakiSoftware/USKB4JIS-Win32/releases/latest)** — `USkey4JIS_<バージョン>_x64.zip`

- 無料です。インストーラーはありません（zip を展開して使います）。
- 「管理者として再起動」を使うと、管理者として実行しているアプリでも変換できます。
- このリポジトリは実行ファイルの配布用です。ソースコードは公開していません。

## 主な機能

- **US 配列の刻印どおりに入力** — Windows の設定は日本語キーボード（106/109）のまま
- **キーボードごとの切り替え** — 外付けの US キーボードだけを変換し、内蔵の JIS キーボードはそのまま
- **IME のオン/オフを好きなキーで** — 例: CapsLock、Alt+`、左 Alt の単押し
- **変換しないアプリを指定** — ゲーム、リモートデスクトップ、仮想マシンなど
- **タスクトレイに常駐** — アイコンのクリックひとつでオン/オフ
- **キーテスター** — 押したキーと、刻印どおりに入力されるかをその場で確認

| 外付けの US キーボードだけを変換 | IME のオン/オフを好きなキーで |
|---|---|
| ![キーボードごとの切り替え：ノート PC の内蔵 JIS キーボードはそのまま、外付けの US キーボードだけを変換](docs/images/ja-keyboards.png) | ![ホットキー：CapsLock や Alt の単押しで IME のオン/オフを切り替え](docs/images/ja-hotkeys.png) |

| 初回起動時の案内 |
|---|
| ![初回起動時の案内：キーボード配列の確認と、IME のオン/オフに使うキーの選択](docs/images/ja-welcome.png) |

## 動作環境

- Windows 10 バージョン 2004 以降、Windows 11（x64。ARM64 版は用意していません）
- Windows のキーボード レイアウトが「日本語キーボード（106/109 キー）」であること
  （日本語版 Windows の標準の設定です。違う場合はトレイアイコンが灰色になり、通知でお知らせします）
- .NET などのランタイムを別途入れる必要はありません

## インストール（zip 版）

Microsoft Store 版は、[ストアのページ](https://apps.microsoft.com/detail/9NH1DS2WTQ1C?hl=ja-jp&gl=JP)からインストールするだけです。以下は zip 版の手順です。

1. [Releases](https://github.com/KeyakiSoftware/USKB4JIS-Win32/releases/latest) から zip をダウンロードします。
2. **zip を展開する前に**、zip を右クリック →「プロパティ」→ 下の「セキュリティ: 許可する」にチェック → OK。
   （実行ファイルにデジタル署名をしていないため、これをしないと起動のたびに警告が出ることがあります）
3. 展開した `USkey4JIS` フォルダーを、使い続ける場所に置きます。
   例: `%LOCALAPPDATA%\Programs\USkey4JIS`
   （「Windows の起動時に開始」はこの場所を覚えるので、あとから動かさないでください）
4. `uskey4jis.exe` を起動します。タスクトレイ（画面右下。「^」の中にあることもあります）に「US」アイコンが出て、初回は設定画面が案内を表示します。

> **「Windows によって PC が保護されました」と表示されたら**
> 署名のないアプリに対する Windows SmartScreen の警告です。「詳細情報」→「実行」で起動できます。
> Windows 11 の「スマート アプリ コントロール」がオンの PC では、署名のないアプリは起動できません。[Microsoft Store 版](https://apps.microsoft.com/detail/9NH1DS2WTQ1C?hl=ja-jp&gl=JP)をお使いください。

ダウンロードしたファイルが本物かどうかは、Releases に書いてある SHA-256 と比べて確かめられます。

```powershell
Get-FileHash .\USkey4JIS_*_x64.zip
```

## 使い方

- **トレイアイコンを左クリック**: 変換のオン/オフ
- **右クリック**: メニュー
  - US 配列として扱うキーボード（キーボードごとの切り替え）
  - 管理者として再起動（zip 版のみ。下の「ご注意」を参照）
  - Windows の起動時に開始（Store 版では設定画面にあります）
  - 設定…（設定画面を開きます）
  - 終了
- 起動中にもう一度 `uskey4jis.exe` を起動すると、設定画面が開きます。Windows の起動時に自動で開始したときは、トレイアイコンだけが出ます。

設定画面では、IME のオン/オフに使うキー（ホットキー）、変換するキーボード、変換しないアプリなどを変えられます。変更はすぐに反映されます。

設定は `%LOCALAPPDATA%\USkey4JIS\settings.json` に保存されます（zip 版の場合）。

## ご注意

- Windows のサインイン画面や、ユーザー アカウント制御（UAC）の確認画面では変換されません。
- 管理者として実行しているアプリ（管理者のコマンドプロンプトなど）では、USkey4JIS も管理者として再起動したときだけ変換されます。トレイのメニューの「管理者として再起動」から再起動できます（zip 版のみ。Microsoft Store 版では、管理者として実行しているアプリでは変換されません）。
- 他のキー配列変換ソフト（キー入れ替えツールなど）と同時に使うと、二重に変換されることがあります。どちらか一方を終了してください。
- zip 版と Microsoft Store 版のどちらか一方だけをお使いください（設定は別々に保存されます）。

## アップデート

Microsoft Store 版は自動で更新されます。

zip 版に自動更新はありません。新しいバージョンは [Releases](https://github.com/KeyakiSoftware/USKB4JIS-Win32/releases) で公開します（右上の「Watch」→「Custom」→「Releases」で通知を受け取れます）。

更新するときは、トレイのメニューから「終了」し、フォルダーの中身を新しいものに置き換えてから起動してください。設定はそのまま引き継がれます。

## アンインストール

Microsoft Store 版は、Windows の「設定」→「アプリ」→「インストールされているアプリ」から削除します。zip 版は次の手順です。

1. トレイのメニューで「Windows の起動時に開始」をオフにしてから「終了」します。
2. `USkey4JIS` フォルダーを削除します。
3. 設定も消すときは `%LOCALAPPDATA%\USkey4JIS` を削除します。

レジストリには「Windows の起動時に開始」をオンにしたときだけ、`HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run` の `USkey4JIS` を書き込みます（1 でオフにすると消えます）。

## プライバシー

USkey4JIS は、押したキーや入力した文字を**記録・保存・送信することはありません**。ネットワークにも接続しません。広告、利用状況の解析、クラッシュ情報の送信も行いません。

キーの変換はすべてお使いの PC の中で、その場で行います。PC に保存するのは設定ファイル（`settings.json`）と、設定画面が異常終了したときのエラー記録（一時フォルダーの `USkey4JIS.Settings.crash.txt`。キー入力は含みません）だけです。

## 不具合の報告・お問い合わせ

- [Issues](https://github.com/KeyakiSoftware/USKB4JIS-Win32/issues) にお寄せください。Windows のバージョン、キーボードの機種、起きたこと・再現手順を書いていただけると助かります。
- メール: keyakisoftware@gmail.com

## 開発者を支援

USkey4JIS は無料です。気に入っていただけたら、[Ko-fi](https://ko-fi.com/keyaki_software) で開発を支援していただけるとうれしいです。

## 使用許諾

無料で使用できます（個人・法人、私用・業務用を問いません）。再配布には許可が必要です。詳しくは [LICENSE](LICENSE) をご覧ください。

Copyright (c) 2026 Keyaki Software. All rights reserved.

---

<a id="english"></a>

## English: use a US (ANSI) keyboard on Japanese Windows

**Type what your US keyboard's keycaps say.**

USkey4JIS is a notification-area app that lets you keep Windows set to the Japanese keyboard layout (106/109 keys) and still type exactly what a US (ANSI) keyboard's keycaps show: Shift+2 types `@`, Shift+; types `:`, and `[` `]` and `'` are where the keycaps say.

Using a laptop's built-in Japanese keyboard together with an external US keyboard? Only the keys typed on the US keyboard are remapped, with no need to switch Windows' settings.

![USkey4JIS key tester: check that your US keyboard types what its keycaps say](docs/images/en-keytester.png)

### Download

**Microsoft Store (recommended)** — installs and updates automatically:

<a href="https://apps.microsoft.com/detail/9NH1DS2WTQ1C"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>

**Zip version** — [latest release](https://github.com/KeyakiSoftware/USKB4JIS-Win32/releases/latest), `USkey4JIS_<version>_x64.zip`. Free; no installer. Choose this one if you need remapping in apps running as administrator, which the Store version does not support.

This repository hosts the executables only; the source code is not public.

### Features

- Type what the US keycaps say, with Windows left on the Japanese layout
- Per-keyboard switching: the built-in JIS keyboard keeps working as usual
- Turn the IME on and off with a key of your choice (e.g. CapsLock, Alt+`, a tap of left Alt)
- Leave chosen apps alone (games, Remote Desktop, virtual machines, …)
- Lives in the notification area: one click turns it on or off

### Requirements

Windows 10 version 2004 or later, or Windows 11 (x64; there is no ARM64 build), with the keyboard layout set to "Japanese keyboard (106/109 key)". No runtime to install.

### Install (zip version)

1. Download the zip from [Releases](https://github.com/KeyakiSoftware/USKB4JIS-Win32/releases/latest).
2. Before extracting it, right-click the zip → Properties → tick "Unblock" → OK (the executables are not code-signed).
3. Put the extracted `USkey4JIS` folder where it will stay, e.g. `%LOCALAPPDATA%\Programs\USkey4JIS` ("Start with Windows" remembers this place).
4. Start `uskey4jis.exe`. A "US" icon appears in the notification area; the first time, the settings window guides you through the setup.

If Windows SmartScreen says "Windows protected your PC", choose "More info" → "Run anyway". With Smart App Control on (Windows 11), unsigned apps cannot run: please use the [Microsoft Store version](https://apps.microsoft.com/detail/9NH1DS2WTQ1C). You can check the download against the SHA-256 in the release notes with `Get-FileHash`.

### Use

Left-click the icon to turn remapping on/off. Right-click it for the menu: keyboards to remap, restart as administrator (zip version only), start with Windows (in the settings window in the Store version), settings, exit. The zip version keeps its settings in `%LOCALAPPDATA%\USkey4JIS\settings.json`.

Notes: keys are not remapped on the sign-in screen or User Account Control prompts. In apps running as administrator, keys are remapped only after USkey4JIS is restarted as administrator too (from its menu; zip version only). Use either the zip version or the Store version, not both. Don't run it together with another key remapper.

### Update / uninstall

The Microsoft Store version updates automatically and is uninstalled from Windows Settings > Apps. For the zip version there are no automatic updates: watch this repository's releases. To update, exit USkey4JIS from its menu, replace the folder's contents, and start it again; settings are kept. To uninstall, turn off "Start with Windows", exit, and delete the folder (and `%LOCALAPPDATA%\USkey4JIS` to remove the settings).

### Privacy

USkey4JIS never records, stores or transmits the keys you press or the text you type, and it does not connect to any network. No ads, analytics or crash reports. Remapping happens entirely on your PC.

### Support

Report problems in [Issues](https://github.com/KeyakiSoftware/USKB4JIS-Win32/issues), or write to keyakisoftware@gmail.com. If you like USkey4JIS, you can support its development on [Ko-fi](https://ko-fi.com/keyaki_software).

### License

Free to use, for personal or business use; redistribution requires permission. See [LICENSE](LICENSE).

Copyright (c) 2026 Keyaki Software. All rights reserved.
