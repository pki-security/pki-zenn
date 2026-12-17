---
title: "ALPNでh2が選ばれたら何が分かる？証明書の名前とは別の交渉"
emoji: "🔎"
type: "tech"
topics: ["security", "tls"]
published: true
---

TLS接続のログにALPN protocol: h2と表示されたら、それはアプリケーションで使うプロトコルの選択に関する情報です。接続相手の名前を検証した、という意味ではありません。SNI、証明書、ALPNの三つを整理します。

![SNI: クライアントが、接続したい名前をサーバーへ通知する。 証明書: クライアントが期待する名前と信頼のつながりを検証する。 ALPN: 双方の対応候補からアプリケーションの方式を選ぶ。](/images/tls-alpn-h2-sni-certificate-checks/alpn.png)

説明用の概念図。実測結果ではありません。

## ALPNは会話の方式を選ぶ

ALPNはApplication-Layer Protocol Negotiationです。クライアントが対応する候補を伝え、サーバーが使う方式を選びます。HTTPの文脈では、h2やhttp/1.1などの識別子が登場します。

同じ暗号化された接続でも、その上でどの形式の会話をするかを合わせる必要があります。

## SNIやSANと役割が違う

SNIはクライアントからサーバーへの名前の通知、SANは証明書に含まれる名前などの識別情報です。ALPNはアプリケーションプロトコルの選択です。

名前の確認に失敗した接続が、ALPNの選択に成功したから正しい相手になるわけではありません。ログの各欄を役割ごとに読みます。

## 診断では提示した候補も残す

ALPNの結果を比べるときは、クライアントがどの候補を提示したか、接続先とポート、TLSを終端した装置を記録します。片方はh2を提示し、もう片方は提示していないなら、条件がそろっていません。

診断用ツールで選択結果が見えても、その後に正しいHTTPのメッセージを送れるかは別の確認です。

## レイヤーごとの報告にする

報告は「TCPなどの接続／TLSの名前・信頼の検証／ALPNの選択／アプリの応答」に分けます。一つの成功を、別の層の成功へ置き換えない構成です。

これにより、証明書担当にHTTPの問題を渡し続けたり、アプリ担当に名前の不一致を見落とさせたりする行き違いを減らせます。

## 一次資料

- [RFC 7301: ALPN](https://www.rfc-editor.org/rfc/rfc7301.html)
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)
- [RFC 9525: Service Identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html)

## もう少し詳しく知りたい方へ

本文で扱った仕組みや運用を、図解や関連する確認項目まで掘り下げる資料です。

- [TLS 1.3の認証：完全ハンドシェイクと再開・0-RTTの違い](https://pki-channel.com/ja/articles/tls13-handshake?utm_source=zenn.dev&utm_medium=referral&utm_campaign=owned_media&utm_content=own-b080-1)
- [TLS証明書検証の流れ：チェーン構築と接続先の確認を分けて理解する](https://pki-channel.com/ja/articles/tls-certificate-validation?utm_source=zenn.dev&utm_medium=referral&utm_campaign=owned_media&utm_content=own-b080-2)

---

資料確認・執筆・図解制作にAIを使用しています。例や確認表は説明用で、実機試験の結果ではありません。
