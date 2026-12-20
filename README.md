# Sumi Grand Pro

**電子ピアノとAndroidスマホで、演奏から録音、弾き直したい一音の編集まで。**

A free, offline Android piano for USB MIDI keyboards. Play, record, edit individual notes, and export WAV or MIDI.

![Sumi Grand Pro – 3D keyboard preview](piano.png)

*3D鍵盤の描画プレビュー / 3D keyboard preview*

[利用条件 / Terms](TERMS.md) · [プライバシー / Privacy](PRIVACY.md) · [権利表示 / Notices](NOTICES.md)

**インストール前に上記をご確認ください。** ベータ版です。小音量から試し、重要な録音は外部に保存してください。開発テスト版とは署名が違います。内部録音がある場合は削除しないでください。

Please review the links above before installing. Start at low volume and export important takes. The public beta uses a different signing certificate from development builds.

## ダウンロード · Download

このページの **Releases → 最新の公開ベータ → Assets** から、末尾が **.apk** のファイルを選んでください。**Code → Download ZIP** にはアプリが入っていません。

Open **Releases**, select the newest public beta, expand **Assets**, and download the **.apk** file. The source archives do not contain the app.

**Android 9以上 · ARM64 · 約142 MB · 日本語 / English**  
無料・広告なし・アカウント不要。内蔵ピアノはオフラインで演奏できます。

## まず一音弾いてみる

1. 対応する電子ピアノのUSB TO HOST端子とスマホをデータ通信対応ケーブルで接続し、**MIDI 接続**をタップ。スマホだけで試す場合は**鍵盤**を押します。
2. 内蔵のStudioで弾いてみてください。**ミキサー**で音量と部屋の響きを調整できます。
3. **録音 → 停止**で聴き返せます。気になる一音は**MIDI 編集**で強さや長さを調整し、WAVまたはMIDIで書き出せます。

## 自分の音で弾く

- 内蔵ピアノに加え、お手持ちのSFZ音源を1つ取り込めます。対応命令には制限があります。取込診断で確認できます。
- 5種類の合成IRによるコンボリューションリバーブ、6バンドEQ、メトロノームを搭載。
- A–Bループで繰り返し確認しながら、ノート、ベロシティ、サステインペダルを編集できます。

## ベータ版へのフィードバック

開発中のアプリです。遅延や音切れは機種や出力先によって変わります。大切な録音はアンインストール前に書き出してください。

動いた機種の報告も歓迎します。**Issues → New issue** に、スマホの機種、Androidのバージョン、鍵盤名、音の出力先、アプリのバージョン、起きたことをお書きください。個人情報や第三者の音源ファイルは添付しないでください。

## English quick start

Android 9 or newer, ARM64, about 142 MB. Free, no ads, no account. Tap **JA / EN** at the top left to change languages.

1. Connect a compatible USB MIDI piano and tap **MIDI In**, or tap **Keys** to try the on-screen keyboard.
2. Play the built-in Studio piano. Adjust reverb and EQ in **Mixer**.
3. Tap **Rec**, then **Stop** to listen back. Use **Edit MIDI** to adjust timing, velocity and sustain. Export WAV or MIDI.

One external SFZ instrument can be imported at a time. Some opcodes are unsupported. This is a beta. Latency and stability depend on your phone and audio output. Export important takes before uninstalling.

Please share your phone model, Android version, keyboard, audio output, app version and steps to reproduce any issues. Reports of working setups are welcome too.

## Credits

The built-in Studio piano uses 120 selected, trimmed and faded samples from [Salamander Grand Piano V3](https://freepats.zenvoid.org/Piano/acoustic-grand-piano.html) by Alexander Holm, licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). See the in-app credits for additional notices.

このページではAPKと使い方を配布しています。 / This repository hosts the app download and user guide.


## Verify the file / 配布ファイルの確認

APK · Sumi-Grand-Pro-v0.32.apk

SHA-256 · `ead23a1ac210c5468f923577e362b6aa394e0dc03bd89e72b337d25d09c590b5`

Signing certificate SHA-256 · `25bcd80550889064cc5019e54f06ff21c5939cd3f97aedab7849bef431818125`

