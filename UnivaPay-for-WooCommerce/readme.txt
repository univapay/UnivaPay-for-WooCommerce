=== UnivaPay for WooCommerce ===
Contributors: yui5m
Tags: credit card, payment request, woocommerce
Requires at least: 6.2.2
Tested up to: 7.2
Requires PHP: 8.2
Stable tag: 0.4.9
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

UnivaPayを使用して、WooCommerceでクレジットカード決済を可能にするプラグインです。

== Description ==

UnivaPayを使用して、WooCommerceでVisa、MasterCard、American Express、Discover、JCB、Diners Clubの決済が利用可能になります。
利用には別途、申込が必要です。
https://www.univapay.com/contactus/form/

== Compatibility ==

このプラグインは WooCommerce 11.4.1 まで対応しています。

= Privacy Policy =

This plugin sends product information, shipping costs and phone number to UnivaPay when you make a payment.
Please read our privacy policy and terms and conditions.
https://www.univapay.com/terms/
https://www.univapay.com/yakkan/

当プラグインで決済時商品情報や送料また電話番号等をUnivaPay側に送信しております。
下記プライバシーポリシーと約款をご一読ください。
https://www.univapay.com/terms/
https://www.univapay.com/yakkan/

== Screenshots ==

1. 設定画面
2. インラインフォーム「支払画面」
3. リンクフォーム「支払画面」

== Changelog ==

= 0.4.9 =
* PHPの最低要件を8.2に変更しました（PHP 8.1以下はサポート対象外）
* WooCommerce 11.4.1、WordPress 7.2対応

= 0.4.8 =
* クラシックチェックアウトのフローを標準の動作に合わせて修正しました
* ログ改善

= 0.4.7 - 2025-06-17 =
* ブロックチェックアウトタイトル対応

= 0.4.6 - 2025-08-29 =
* WooCommerce9.8以降チェックアウトフォームバリデーション対応

= 0.4.5 - 2025-04-24 =
* 3DS、タイムアウト対応、電話番号

= 0.4.4 - 2024-10-07 =
* 重複課金バグ修正

= 0.4.3 - 2024-09-24 =
* 小数点バグ修正

= 0.4.0 - 2024-09 =
* PHP 8対応の更新
* WooCommerceのブロックチェックアウト対応
* バグ修正

= 0.3.4 - 2023-03-30 =
* SDKの更新、決済フォームの表示に関する軽微な修正

= 0.3.3 - 2023-03-30 =
* カード決済時、決済ステータスが保留の場合決済完了まで再取得するよう修正

= 0.3.2 - 2023-03-28 =
* その他決済を利用しない場合カードフォームを自動表示するように修正

= 0.3.1 - 2022-09-05 =
* 注文ステータス変更機能を追加

= 0.3.0 - 2022-07-25 =
* 決済システム接続先変更

= 0.1.0 - 2020-08-24 =
* 初期リリースクレジットカード決済のみ対応
