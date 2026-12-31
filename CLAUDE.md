# Tokyo On Foot — セッションの入口

⚠️ このリポジトリは PUBLIC。個人情報・鍵を置かない。

## 原則の文書（作業の前に読む）

- 誰の何のための物か・やらないこと: @docs/PRODUCT.md
- 見た目と言葉の原則: @docs/DESIGN.md
- 守るもの: @docs/SECURITY.md
- 変更を確かめるとき: `.claude/skills/verify/SKILL.md`

## 現在地（2026-12-30）

- **2026-12-30 山手線一周のページ**：`yamanote.html`＋`yamanote.css`。山手線を外回りで30駅。**このページだけ、ほかのページ（和紙と藍）と違うポップな見た目**（オーナーの指定。太い線・緑／桃／黄／水色・見出しは M PLUS Rounded 1c の極太、本文は Zen Maru Gothic。書体は8案の見本からオーナーが選んだ。`style.css` は読み込まない）。出発の駅は30駅から選ぶ（初期値なし。ページに特定の駅を置かない）。区間ごとにルーレットを1回まわして、歩くか電車かを決める（8マス中、電車は1マス。歩きが3駅続くと2、4駅で3、5駅からは4マス。電車に乗ると1に戻る。結果は回す前に保存するので回し直しはできない）。歩きが出たら、その区間の Google マップのボタンが出る。着いた駅を押すと時刻・距離・到着の予想・スタンプ。お題・きっぷ・おやつ・座って15分・X への投稿とコピーは、オーナーの指示で外した。記録は端末の中だけ（localStorage `yamanote.v4`）。「進み具合を共有」は、記録を URL の # 以降に入れたリンクを作る（サーバーには送らない。押した時点の写しで、自動では更新されない。開いた人は見るだけで、その人の端末の記録は書き換えない）。距離は駅と駅の直線×1.3の目安（合計 約42km。Google マップの徒歩は池袋発の3本の合計で約38.5km）。経路は Google マップへ駅名で渡す（「◯◯駅 山手線」。座標だと近くの店の名前に変わる・「東京都」を付けると大塚と新大久保が読まれない）。一周の経路は経由地が9つまでなので10駅ずつ3本。入口と `sitemap.xml` には載せていない（専用 URL だけ）。このページは入口から独立した専用ページとして扱う：入口へ戻るボタンも置かない（2026-12-30 オーナー「戻るボタンはいらない」。入口に載せないと決めたページに、入口への導線だけ足さない）
- 2026-12-28 原則の文書（`docs/PRODUCT.md`・`docs/DESIGN.md`・`docs/SECURITY.md`）と、確かめ方のスキルを足した。コードは変えていない
- **2026-12-23 速さ・検索・ORI の表記**：写真16枚に `width` `height`（700×700）、入口の2組目以降の12枚に `loading="lazy"`。入口の title を「Tokyo On Foot | 東京を歩いて遊ぶ4つの企画」に（下層4ページの title と OGP の題は変えていない）。`sitemap.xml` の更新日はページごとの最終更新日（入口・ORI＝2026-12-23、ほか3ページ＝2026-10-23）。内容を変えたら、そのページの `lastmod` も直す。ORI：時間の表記を「1時間」の形に（ボタン・板・共有文。板は数字＋小さい「時間」）、幅360px以上で5つが1行に収まるようボタンの左右と間を詰めた（`#times`・`#times button`。320pxでは2行）。外部リンク「経路」「Xに投稿」に ↗（`.pf a::after`）
- **2026-11-02 ORI の帰る駅**：初期値なし。端末に保存した値（localStorage `ori.home`）だけを使う。帰る駅は人ごとに違うので、ページに特定の駅を初期値や例として置かない（共有文の例も置かない）。未入力・一覧にない駅で引くと入力欄の横に「都内の駅から選ぶ」。入力の末尾の「駅」・「ケ」・空白は吸収して照合する。引く前は「経路・Xに投稿・コピー」を出さない（`.pf[hidden]`）。候補を広げても駅が出ないときは、ボタンの横に「範囲か時間を広げる」（既定の都心・1.5h で約70駅が該当。647駅で確認済み）。`07fa206` `f5ded98`・本番と Artifact 版（v17）に反映済み
- ORI の未対応（2026-11-02 検収で判明・前からある挙動）：候補がなく探す幅を広げたときも、板の時間は選んだ値のまま（例：初台→吉祥寺は直線約9.9kmで「1.5時間」）。どう見せるかが未決。NORI の「時間」の表の見出し「2h・4h・8h」も英字のまま（文字のルール2）
- **2026-10-20 SEO/Search Console**：5ページに canonical・OGP（`img/og.jpg`）・Twitter カード、`robots.txt`・`sitemap.xml` を追加（`a2de21a`・本番反映済み）。Search Console（個人アカウント）に URL プレフィックス `https://tokyo-on-foot.vercel.app/` を登録・所有権確認済み・sitemap 送信済み（送信直後は「取得できませんでした」表示。数日後に再確認）。検証メタは index.html の `<head>`、削除すると所有権が失効する
- `index.html`（入口・4企画のカード）＋ 下層 `ori.html` `nori.html` `iwakan.html` `kiguya.html`（説明→最後に遷移先）＋ `style.css` ＋ `img/`（16枚・各企画4枚の正方形・計2.1MB）。ORI の抽選は `ori.html` の末尾。構成は j-cat.co.jp の事業一覧の比率（番号・英字大・和文小・正方形写真・1px罫・pillボタン）
- 世界観 v2：藍 #1F3352 ／ 和紙の白 #F7F4EE＋薄い粒 ／ 金茶 #B08A4A。書体＝Crimson Pro（英字）・Shippori Mincho B1（和文見出し）・Zen Kaku Gothic New（本文）。生成り #F1ECE2 は廃止
- 4企画：01 ORI（抽選つき・帰る駅はユーザー指定・範囲＝都心10区／23区／都内。駅→区の対応は国土数値情報 N03-2025 東京都で点を区に落とした。多摩の駅は区なし）／02 NORI（nori-olive-eta.vercel.app へ）／03 違和看／04 危惧屋（X の #危惧屋 へ）
- 写真の出典は `~/ai-projects/personal/knowledge/2026-10-19_tokyo-street-photo-sources/raw/candidates/photo-meta.tsv`（Unsplash・Pexels・ぱくたそ。クレジット不要の16枚だけを使用。Commons は未使用）
- 危惧屋の「候補」枠（12件）は 2026-10-23 追加。創業年は 2026-10-23 に取材記事・店側表記で裏取り済み（6軒一致、ピース＝1955創業/1962現在地、山城屋＝1897創業/1953酒場、朝松庵は年が割れるため「明治から続く」）。出典は `~/ai-projects/personal/knowledge/2026-10-23_kiguya-candidates-tokyo23/digest.md`
- 傘の一行（キャッチ）は未決。入口の見出し下は事実の一行「東京を歩いて遊ぶ、4つの企画。」を置いている。文字のルールは `~/ai-projects/audits/2026-10-22_tokyo-on-foot-copy/style-rules.md`（2026-10-23 全文見直し・コールドリーダー検収済み）。企画の正本・未決事項はオーナーのメモリ（tokyo-on-foot-project）
- Artifact 版（claude.ai/artifact/A1zXELsKZCop3NCtFpoLMa・非公開）は index をページ、他を files として同じ内容を公開。更新はこのリポジトリ → Artifact の順。files だけの差し替えはできないので、ページの index.html を read で取って一緒に publish する。ページを足すときは `scratchpad/gen.py` 相当の生成でなく、各 html を直接編集してよい

## インフラ情報
- Vercelアカウント: 個人アカウント / team slug `omt1990`（push で自動デプロイ。CLI 直デプロイ禁止）
- Supabase: 不要（データを持たない）
- GitHubリポジトリ: omt1990/tokyo-on-foot（PUBLIC）。push は `GH_TOKEN=$(gh auth token --user omt1990) git push`、コミットの author は個人アカウントのアドレスを指定する（このマシンの git 既定は別アカウント）
- 本番URL: https://tokyo-on-foot.vercel.app（2026-10-13 接続。デプロイの成否は GitHub の deployments → statuses で見る）
- ステータス: LIVE
- 区分: 個人
