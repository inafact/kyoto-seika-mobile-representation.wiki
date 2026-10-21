# 講義内で扱うソフトウェアやサービス、開発環境について

## Visual Studio Code

https://code.visualstudio.com/Download

![fig](./assets/20261014/app1.jpg)

リンクからインストーラーをダウンロードして開き、アプリケーションをインストールします

![fig](./assets/20261014/app2.jpg)

Visual Studio Code からもターミナルを開くことができますが、別のエディターを使う場合などは、OS標準のターミナルアプリケーションを使用してください

macOSの場合は

```
/Applications/Utilities/Terminal

(アプリケーション → ユーティリティ → ターミナル)
```
にあります


## Node.js

https://nodejs.org/ja/download

![fig](./assets/20261014/app3.jpg)

上記のダウンロードページから適当な手段を選んでインストールします

特にこだわりが無ければ「macOS インストーラー（.pkg）」をダウンロードして開きインストールするのが手順としてはシンプルです


## Cloudflare

https://www.cloudflare.com/

![fig](./assets/20261014/cf1.jpg)

![fig](./assets/20261014/cf2.jpg)

![fig](./assets/20261014/cf3.jpg)

画面右上「ログイン」ボタンからサインイン画面へアクセスし、適当なメールアドレスとパスワードでアカウントを作成してください

![fig](./assets/20261014/cf4.jpg)

登録したメールアドレス宛に確認メールが届きます。「メールを確認する」で認証します

![fig](./assets/20261014/cf5.jpg)

管理画面にアクセス出ていれば完了です


## Xcode

https://developer.apple.com/jp/xcode/

基本的に最新版の使用を前提とします。2026年10月中旬時点では `27.1` です

![fig](./assets/20261021/xc1.jpg)

App Store アプリからダウンロード・インストールしてください

ベータ版や使用している macOS のバージョンに合わせた旧バージョンが必要な場合は [Apple Developer ウェブサイトのダウンロード一覧](https://developer.appLle.com/download/all/)（＊要Apple Accountサインイン）から手動でインストーラーをダウンロードしてインストールすることもできます

### Apple Accounts へのサインイン

![fig](./assets/20261021/xc2.jpg)

設定画面を開き、_`Apple Acccounts`_ から使用する Apple Account でサインインし、チームとして「自分の名前 (Personal Team)」が表示されるようになることを確認します

![fig](./assets/20261021/xc3.jpg)

### インストールされているコンポーネントの確認

設定画面を開き、_`Components`_ → _`Platform Support`_ から現在使用しているモバイルデバイス（iPhone / iPad）のiOSバージョンと合致するものが正しくインストールされているかを確認します

![fig](./assets/20261021/xc4.jpg)

### 使用しているモバイルデバイスとのペアリング

自身でビルドしたアプリケーションのiOSデバイス実機上での実行は、開発用途であれば、Apple Dveloper ウェブサイトにログイン可能な Apple Account を用意した上で、iOSデバイス側でもいくつかの設定をすることで可能になります。

1. インストール先のiOSデバイスをケーブルでMacに接続し、iOSデバイス側の「このコンピュータを信頼」をタップして信頼します（ペアリング）。
2. iOSデバイスの _**設定**_ > _**プライバシーとセキュリティ**_ > _**デベロッパモード**_ をオンにします（iOS 16以降で必須）。
   - この項目は、Macとの開発用接続が検出されるまで表示されません。表示されない場合は、ケーブル接続したままXcodeを開き、該当のiOSデバイスを実行先に選んでから確認してください。
   - オンにすると再起動を求められ、再起動後にもう一度確認と端末パスコードの入力があります。
3. Xcodeからの初回のインストール・実行には「開発元を信頼していない」などのエラーが出てアプリが起動しません。
   - iOSデバイスの _**設定**_ > _**一般**_ > _**VPNとデバイス管理**_ で、自分の開発元を「信頼」してください。
   - この認証は、その開発元のアプリを端末からすべて削除するまで有効です。

### Apple Developer Program 未登録状態での制限

Apple Developer Program でサブスクリプション費用を支払ってプログラムに登録しない限り、App Store での公開以外にもTestFlightでの配布・Ad Hoc配布も含め基本的にアプリの配布ができません。

自分のデバイス以外で試してもらう場合、その人のiOSデバイスを自分のMacに接続して直接インストールできるケースもありますが、その場合も下記のような制限の対象になります。

### 開発・アプリの実機インストールに関連する主な制限事項

| 項目                         | 上限    | 有効期限    |
| ---------------------------- | ------- | ----------- |
| App ID                       | 10件    | 7日で失効   |
| 登録デバイス                 | 3台     | 7日で失効   |
| 1台あたりのインストール数    | 3アプリ | —           |
| プロビジョニングプロファイル | —       | 発行から7日 |

### 開発するアプリケーション内で使えない主な機能（Capability）

https://developer.apple.com/help/account/reference/supported-capabilities-ios/

| 機能                                          | 無料枠                       |
| --------------------------------------------- | ---------------------------- |
| プッシュ通知                                  | 不可                         |
| iCloud（CloudKitを含む）                      | 不可                         |
| Sign in with Apple                            | 不可                         |
| NFC（Core NFC）                               | 不可                         |
| Network Extension（自作VPNなど）              | 不可                         |
| Family Controls / DeviceActivity              | 不可                         |
| Wi-Fi情報の取得（SSIDなど）                   | 不可                         |
| Accessory Setup Extension                     | 不可                         |
| アプリ内課金                                  | 不可                         |
| MapKit                                        | 地図表示は可、経路案内は不可 |


