---
name: verify
description: Tokyo On Foot のページを変えたあと、PR を出す前に使う。5つのページの表示と、ORI の抽選を手元で確かめる。
---

# 確かめ方（Tokyo On Foot）

ビルドもテストも無い。手元で配って、目で見る。

```bash
python3 -m http.server 4316 --bind 127.0.0.1
```

## 見ること

`http://127.0.0.1:4316` を、幅 375px と 320px で開く。

1. `index.html`・`ori.html`・`nori.html`・`iwakan.html`・`kiguya.html` が開き、写真が全部出る
2. 横にはみ出さない。5ページとも、次の値が 0 になる
   `document.documentElement.scrollWidth - document.documentElement.clientWidth`
3. コンソールにエラーが無い
4. ORI：帰る駅を入れて「駅ガチャを引く」→ 駅・歩く時間・経路が出る。帰る駅を空にしたとき、一覧に無い駅のときも見る
5. 暗い配色でも読める
6. ページの中身を変えたら、`sitemap.xml` の `lastmod` も変えたか

一度に何ページも開くと、この簡易サーバーは写真を取りこぼす。1ページずつ見る。

## 確かめられないもの

- iPhone・Android の実機での見え方
- リンク先の別のアプリの動き

## 報告の形

通ったもの／通らなかったもの／動かせなかったもの、の3つに分けて書く。
