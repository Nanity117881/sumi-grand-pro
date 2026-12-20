# Sumi Grand Pro

**A free Android piano designed for a MIDI keyboard.** Bring your own SFZ instruments, shape the room with convolution reverb and record a performance on your phone.

[English](#english) · [日本語](#日本語) · [Releases](https://github.com/Nanity117881/sumi-grand-pro/releases)

![Sumi Grand Pro – 3D keyboard preview](piano.png)

## English

### Why I made this piano

*20 December 2026*

At a computer, I can sit down with a piano library larger than 10 GB, adjust the EQ and reverb, and record until I have a take I like. The hard part is having that setup where the piano is.

A student may have access to a practice room but little budget for a computer. A beginner may already have a keyboard and just want a more inspiring sound. And when you play in different places, bringing a laptop and a sample library to every session gets old. I wanted a setup I could carry in my pocket, too. That's how Sumi Grand Pro started.

Keep the touch of your own keys. The phone supplies the piano sound, the room and the recorder. Try a quiet passage in a small studio, switch to a hall, then listen back to how the notes overlap when you lift the pedal.

### Get started in a minute

**Android 9+ · ARM64 · about 142 MB · free · no ads or account required.** Review the [terms](TERMS.md), [privacy notice](PRIVACY.md) and [credits](NOTICES.md) before installing. In [Releases](https://github.com/Nanity117881/sumi-grand-pro/releases), open the beta and choose **Sumi-Grand-Pro-v0.32.apk** under **Assets**. The source ZIP contains documentation. Development builds have a different signature. Export and verify your recordings before removing any build.

No keyboard handy? Start at low volume, tap **Keys** and try **Studio**. It's included and works offline. Tap **JA / EN** at the top left to switch languages.

### Connect your keyboard

MIDI tells the phone which keys you press, how hard you play and when you use the pedal. Listen through the phone or wired headphones. If you hear two pianos, lower the keyboard's own speaker volume. Bluetooth audio may feel late.

| On your instrument | Connection to a USB host-capable Android phone |
|---|---|
| Square USB-B marked USB TO HOST | USB-B to USB-C data cable, or a USB printer cable plus a USB OTG adapter |
| USB-C with USB MIDI support | USB-C data cable. A charge-only cable won't work. |
| Round five-pin MIDI OUT | Connect to MIDI IN on a class-compliant USB MIDI interface, then connect the interface to the phone via USB OTG. |

Power the instrument, connect it, grant USB access if prompted and tap **MIDI In**. Choose the device if listed. Check the instrument manual for USB MIDI support. The USB port for a flash drive usually serves a different purpose. A bus-powered keyboard may need a powered hub.

### Explore SFZ instruments

An SFZ is a text map telling the player which recording to play for each key and touch. The audio usually lives in a separate folder. You can explore a wide range of open-license and commercial libraries that provide compatible SFZ files and accessible samples. Check the license and format before buying. Proprietary player libraries and encrypted samples are not supported.

Extract the ZIP without moving or renaming its contents. In the instrument menu choose **Import SFZ**, grant access to the parent folder containing both the .sfz file and its samples, then select the instrument from the list. For example, if Piano contains Maps and Samples, choose Piano. Read **View SFZ report** if notes are missing or the response sounds different.

This beta stores **one imported instrument at a time** alongside Studio. A successful import replaces that slot. Keep the originals. Some SFZ instructions are unsupported. Large libraries need free storage and a capable phone. Try a smaller instrument first.

### From practice to a take

**Mixer** offers high-quality convolution reverb using five synthetic room responses and a six-band parametric EQ. Reverb gives each note a space to fade into. EQ lets you soften a sharp treble or clear up a heavy bass. Save favorite settings as presets and lock controls to help avoid accidental changes.

Tap **Rec**, play, then tap **Stop** to listen before saving. Sessions longer than ten minutes are possible with sufficient storage and stable operation. Test your setup first. Export WAV for a practice log or to pair with separately recorded video. The recorder captures the app's sound, not a microphone or camera.

Use **Edit MIDI** to loop a phrase, move a note, change its length or strength, or adjust sustain. MIDI saves performance instructions. Editing them leaves an existing WAV unchanged. Export important takes and check the files before updating or uninstalling.

This is a beta. Latency and dropouts vary by device and audio output. For a live show, test the entire setup and keep a backup. In [Issues](https://github.com/Nanity117881/sumi-grand-pro/issues), share your model, Android version, keyboard, audio output and steps to reproduce a problem. Keep personal data, recordings and third-party samples out of public posts.

## 日本語

### このピアノを作った理由

*2026年12月20日*

パソコンがあれば、10 GBを超えるピアノ音源を選び、イコライザーで音色を整え、リバーブで好みの響きをつくって、納得がいくまで録音できます。けれど、弾きたいピアノのそばに、いつもその環境があるとは限りません。

練習室は借りられても、音源を快適に動かせるパソコンにまで予算を回せない学生。手元の電子ピアノで、もっと好きな音を探したい初心者。練習や本番のたびに、パソコンと音源を持ち歩く人。私自身も、もっと身軽に、好きな音で弾きたいと思っていた一人です。そこから Sumi Grand Pro は生まれました。

**いつもの電子ピアノやMIDIキーボードをスマホにつないで弾くために設計した、無料のAndroidピアノ音源です。** 指になじんだ鍵盤はそのままに、音色と空間の響きを選び、演奏を録音できます。小さなスタジオとホールで同じフレーズを弾き比べてみてください。ペダルを離したあとに残る響きの違いまで、録音して聴き返せます。

### まずはスマホだけで一音

**Android 9以上・ARM64・約142 MB。広告なし、アカウント不要です。** インストール前に[利用条件](TERMS.md)、[プライバシー](PRIVACY.md)、[権利表示](NOTICES.md)をご確認ください。[Releases](https://github.com/Nanity117881/sumi-grand-pro/releases)でベータ版を開き、**Assets** にある **Sumi-Grand-Pro-v0.32.apk** を選びます。ソースコードのZIPにはアプリ本体は入っていません。開発版とは署名が異なります。削除する前に必ず録音を書き出し、再生できることを確認してください。

少し試したいだけなら、音量を下げて **「鍵盤」** をタップしてください。内蔵ピアノ **Studio** は追加ダウンロードなしで、オフラインでも演奏できます。言語は左上の **JA / EN** で切り替えられます。

### 電子ピアノとスマホをつなぐ

MIDIは、どの鍵盤をどの強さで弾いたか、いつペダルを踏んだかをスマホに伝えます。音はスマホ側から出るので、まずはスマホのスピーカーか有線イヤホンで確認してください。音が二重に聞こえたら電子ピアノ本体の音量を下げます。Bluetoothイヤホンでは音が遅れて聞こえることがあります。

| 電子ピアノ側の端子 | USBホスト機能に対応したスマホへのつなぎ方 |
|---|---|
| 四角いUSB-B端子（USB TO HOST） | USB-BとUSB-Cを結ぶ通信ケーブルを使います。プリンター用USBケーブルにスマホ用のUSB OTG変換アダプターを付けても接続できます。 |
| USB MIDI対応のUSB-C端子 | 両端がUSB-Cのデータ通信対応ケーブルを使います。充電専用ケーブルは使えません。 |
| 丸い5ピンのMIDI OUT端子 | USB MIDIインターフェースのMIDI INにつなぎ、USB OTG経由でスマホに接続します。専用ドライバー不要の対応機種を選んでください。 |

楽器の電源を入れて接続し、USBの許可を求められたら接続先を確認して許可します。**「MIDI 接続」** をタップし、候補が表示されたら楽器を選びます。USBメモリー用の端子とは用途が異なるため、楽器の説明書でUSB MIDIに対応する端子を確認してください。スマホから電源を取る鍵盤では、電源付きUSBハブが必要になる場合があります。

### SFZで好みの音源を追加する

SFZは「どの鍵盤をどの強さで弾いたら、どの録音を鳴らすか」を書いたテキストファイルです。実際の音は別のフォルダーに入っていることが多く、.sfzだけでは鳴りません。

世界中の制作者が公開しているオープンライセンスのピアノから、市販の音源まで、対応するSFZと録音データがあれば幅広い音を試せます。購入前にファイル形式と利用条件をご確認ください。専用プレーヤーが必要な独自形式や暗号化された音源には対応していません。

ZIPを展開し、中の名前や配置を変えずに、音源メニューの **「SFZ を取り込む」** を選びます。.sfzと録音データの両方が入った親フォルダーへのアクセスを許可し、一覧から弾きたい音源を選びます。たとえば「Piano」の中に「Maps」と「Samples」が並んでいたら、選ぶのは「Piano」です。鳴らない音があるときは **「SFZ 取込診断を確認」** を開いてください。

内蔵Studioとは別に、**取り込んでおける音源は一度に1つ**です。次の取り込みが成功すると入れ替わります。元のファイルは残しておいてください。SFZの一部の命令には未対応です。大容量音源には十分な空き容量と端末性能が必要なので、まずは小さな音源で試すのがおすすめです。

### 響きをつくり、録音を聴き返す

**「ミキサー」** には、5種類の空間の響きを合成したデータを使う高品質なコンボリューションリバーブと、6バンドのパラメトリックEQを搭載しました。余韻を広げたいときはリバーブを、高音が耳に刺さるときや低音がこもるときはEQを調整してみてください。気に入った設定はプリセットに保存でき、演奏中の誤操作を減らすロック機能もあります。

**「録音」** を押して演奏し、**「停止」** すると保存前に聴き返せます。空き容量と動作環境が整えば10分を超える録音にも対応します。本番前に同じ環境でお試しください。録音するのはアプリの演奏音です。WAVで書き出せば練習記録にしたり、別に撮影した映像と合わせたりできます。マイク録音や動画撮影の機能はありません。

**「MIDI 編集」** では、横に時間、縦に音の高さを並べたピアノロールで、気になる小節を繰り返し聴きながら、音の位置・長さ・強さやペダルの踏み替えを直せます。MIDIに記録されるのは演奏の情報です。編集しても書き出し済みのWAVは変わりません。

ベータ版のため、端末や音の出力先によって遅延や音切れが起こる場合があります。大切な収録やライブでは予備の手段を用意し、更新や削除の前には録音を書き出して確認してください。[Issues](https://github.com/Nanity117881/sumi-grand-pro/issues)に動作報告をいただける場合は、端末名、Androidのバージョン、鍵盤名、出力先、再現手順をお知らせください。公開される投稿に個人情報、録音、第三者の音源を添付しないでください。

## Verify the file / 配布ファイルの確認

APK · Sumi-Grand-Pro-v0.32.apk

SHA-256 · `ead23a1ac210c5468f923577e362b6aa394e0dc03bd89e72b337d25d09c590b5`

Signing certificate SHA-256 · `25bcd80550889064cc5019e54f06ff21c5939cd3f97aedab7849bef431818125`


