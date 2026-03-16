Here is the Japanese translation of the README markdown chunk:

# txt2hash
English README: [README.md](README.md)

テキストをSHA256およびBLAKE3ハッシュに変換するシンプルなウェブツール。

## デモ
デモは https://code4fukui.github.io/txt2hash/ で利用できます。

## 機能
- UTF-8、Base64、Hex入力エンコーディングをサポート
- Hex、Base64エンコーディングのSHA256とBLAKE3ハッシュを出力
- 出力バイト長を調整可能

## 要件
ブラウザ上で完全に動作するため、特別な要件はありません。

## 使用法
1. "Input"テキストエリアに変換したいテキストを入力します。
2. 入力エンコーディング(UTF-8、Base64、またはHex)を選択します。
3. 出力エンコーディング(Hex、Base64)と必要な出力バイト数を選択します。
4. SHA256とBLAKE3ハッシュが"Output"セクションに表示されます。

## データ/API
このツールは次のオープンソースライブラリを使用しています:
- [SHA256](https://github.com/code4fukui/SHA256)
- [BLAKE3](https://github.com/code4fukui/BLAKE3)
- [Base16](https://github.com/code4fukui/Base16)
- [Base64](https://github.com/code4fukui/Base64)

以下の日本語マークダウンチャンクを生成します。

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
