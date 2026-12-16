# Apographa

19〜20 世紀初めに刊行されたギリシャ語・ラテン語の校訂本のスキャンを OCR し、全行を画像と照合して文字に起こしたテキストの集まり。[Archeion-corpus](https://github.com/pithos-day/Archeion-corpus) はここからテキストを取り込む。

## 構成

`texts/<id>.json` がテキストの本文。箇所の配列で、1 行が 1 箇所。

```json
[
{"loc":"1","text":"…","verse":true},
{"loc":"2","text":"…","verse":false,"witness":"Schol. …"}
]
```

| 項目 | 中身 |
| --- | --- |
| `loc` | 箇所。底本の番号（断片・詩行・注の見出しなど）。巻に分かれた作品は「巻.行」（`1.1` は第 1 巻 1 行） |
| `text` | 本文。底本の印刷のとおり（誤植や綴りも直さない）。Unicode NFC |
| `verse` | 詩行なら `true` |
| `witness` | 断片を伝える典拠（著者・作品・箇所）。ある場合だけ |

id は `<著者>/<作品>/<版>` の形のパスで、[Archeion-corpus](https://github.com/pithos-day/Archeion-corpus) の id の付け方に合わせてある。巻に分かれた作品も 1 つのファイルにまとめ、巻の番号は `loc` に入れる。

## ライセンス

テキストは [CC BY-SA 4.0](LICENSE.md)。
