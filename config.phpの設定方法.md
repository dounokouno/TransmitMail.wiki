# config.phpの設定方法

## 送信先メールアドレス

    define('TO_EMAIL', 'info@example.jp');

複数の宛先に送信する場合、 `define('TO_EMAIL', 'info@example.jp,test@example.jp');` と書く。

## 送信メール件名

    define('TO_SUBJECT', '［株式会社テスト］お問い合わせ');

## 自動返信

    define('AUTO_REPLY', true);

true=>自動返信する、false=>自動返信しない

## 自動返信メールの宛先

    define('AUTO_REPLY_EMAIL', 'メールアドレス');

上記の場合、入力画面の `<input type="text" name="メールアドレス" />` の value 宛に送信されます。

## 自動返信メールの件名

    define(AUTO_REPLY_SUBJECT, '');

空の場合は送信メール件名が設定されます。

## 自動返信メールの送信元メールアドレス

    define('AUTO_REPLY_FROM_EMAIL', '');

空の場合は送信先メールアドレスが設定されます。

「システム上のメール送信元」と「自動返信メールの送信元」（返信先）を分けたい場合などにご利用ください。

## アクセス拒否

    define('DENY_HOST', '');

拒否ホスト名またはIPアドレスを正規表現で記述（複数あれば「|」（パイプ）で区切る）

* 例1）前方一致は先頭に ^ をつける → `^192.168.1.*`
* 例2）後方一致は末尾に $ をつける → `*.example.jp$`
* 例3）上記両方を設定する場合 → `^192.168.1.*|*.example.jp$`

## その他設定情報

上記に紹介した以外にも設定を変更可能な項目があります。

詳しくは ./conf/config.php をご覧ください。