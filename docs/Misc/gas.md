# Google Apps Script

## Spreadsheet

### シートの読み込み

```javascript
var ss = SpreadsheetApp.getActiveSpreadsheet();
var sheet = ss.getSheetByName("シート1");
```

### セルにアクセス

```javascript
// 参照
var val = sheet.getRange("B10").getValue();

// 更新
sheet.getRange("B10").setValue("ここはB10")
```

## 実装

### 日付

```javascript
const today = Utilities.formatDate(new Date(), 'Asia/Tokyo', 'yyyyMMdd');
```

## HTTP通信

`UrlFetchApp.fetch()`を使う。

### Get

```javascript
const resp = UrlFetchApp.fetch(url);
```

### Post

`key1=value1&key2=value2&...`形式のpayloadで元が辞書型の変数であれば、文字列を組み立てる必要はなく辞書型をそのまま指定すればよい。

```javascript
const payload = {
  key1: "value1",
  key2: "value2"
}

const resp = UrlFetchApp.fetch(url, {
  method: 'post',
  payload: payload
})
````

## UI

[Class Browser、`inputBox()`、`msgBox()`はdeprecated](https://developers.google.com/apps-script/reference/base/browser?hl=ja)

### アラートダイアログ

```javascript
const ui = SpreadsheetApp.getUi();
const result = ui.alert(message_string);
```

[Google Workspace ドキュメントのダイアログとサイドバー  |  Apps Script  |  Google for Developers](https://developers.google.com/apps-script/guides/dialogs?hl=ja#alert_dialogs)

### テキスト入力 (prompt)

```javascript
const ui = SpreadsheetApp.getUi();
const result = ui.prompt(title, msg, ui.ButtonSet.YES_NO);
const button = result.getSelectedButton();
const input = result.getResponseText();

if (button == ui.Button.YES) {
    // OK押下の処理
    Logger.log("input text: " + input);
}
```

[Google Workspace ドキュメントのダイアログとサイドバー  |  Apps Script  |  Google for Developers](https://developers.google.com/apps-script/guides/dialogs?hl=ja#prompt_dialogs)

## プロパティ

[プロパティ サービス  |  Apps Script  |  Google for Developers](https://developers.google.com/apps-script/guides/properties?hl=ja)

ハードコードしたくないパラメタ類はプロパティを使って外部入力可能。いくつか種類がある。

- スクリプトプロパティ
- ユーザープロパティ
- ドキュメントプロパティ

## トリガー

### シンプルなトリガー

[シンプルなトリガー | Apps Script | Google for Developers](https://developers.google.com/apps-script/guides/triggers?hl=ja)

- `onEdit(e)`: スプレッドシートの値が更新されたら起動
