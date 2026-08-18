# Storyboard Pro OL尺表示スクリプト

Version 0.2.2

Transitionの前後カットへ、既存Panel Captionのいちばん右端の欄を使って次のような短い注記だけを書き込みます。

```text
（OL尺12f含む）
```

新しいCaption欄は作りません。実行機能も `OL_WriteTimingBreakdown` の1つだけです。

## 確認環境

- macOS
- Toon Boom Storyboard Pro 25.2.1（build 25186）

ほかのOS・バージョンは未確認です。この注記は、`Preserve project length when adding transitions` を有効にした運用で、Transition尺が前後Sceneへ半分ずつ加算される前提の推定値です。使用前にプロジェクトのバックアップを作成してください。

## 書き込み位置

- Transition直前Scene：最終Panel
- Transition直後Scene：先頭Panel
- 1つのPanelが前後両方のTransitionに接する場合：寄与フレームを合計して1行だけ記載
- Transitionに接していないPanel：何も追加しない

右端欄の既存本文と書式は残し、その末尾へ一段下げて追記します。スクリプト自身が以前書いたOL注記だけを更新します。

## 奇数フレーム

公式資料に25fの端数を左右どちらへ渡すかの記載がないため、未確認時は次のように範囲表示します。

```text
（OL尺12–13f含む）
```

実機で分配が確定したら、スクリプト冒頭の `oddFrameExtraGoesTo` を `"outgoing"` または `"incoming"` に変更できます。

## v0.1.xで作った余計な欄

`OL尺内訳（自動）`、`OL Timing`、`OL_TIMING` のうち、内容が空またはv0.1.xの自動生成文だけの欄は、v0.2.0の初回実行時に削除します。手書き内容が混じっている欄は削除しません。

## 導入・更新

1. Storyboard Proで `Windows > Script Editor` を開きます。
2. `OL_TimingBreakdown.js` をImportします。すでに導入済みなら、更新後にScript Editorで一度別のスクリプトを選び、再度このスクリプトを選びます。
3. Scriptingツールバーには `OL_WriteTimingBreakdown` だけを登録します。
4. 実行後、PDFプロファイルで、完了画面の `使用欄` に表示された既存Captionを出力対象にします。

通常はCaption名の設定不要です。特定の既存欄へ固定したい場合だけ、冒頭の `targetCaptionName` に正確な名前を指定してください。

## 変更しないもの

- Scene尺
- Panel尺
- Transitionの種類と尺
- 既存メモ本文
- PanelやSceneの構造
