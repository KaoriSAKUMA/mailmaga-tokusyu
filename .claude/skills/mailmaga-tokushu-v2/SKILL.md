---
name: mailmaga-tokushu-v2
description: 株式会社千葉キャリの求人サイト「ちばキャリ」向け、特集メルマガ（TEXT版）を自動生成するスキル。ユーザーが「特集メルマガ」「/mailmaga-tokushu_v2」「特集ページからメルマガを作って」「特集ページのURLとIDでメルマガ作成」といった依頼をした場合に必ず使用する。特集ページURLとIDを渡すだけで、求人情報の収集、UTMパラメータ設定、関連コンテンツ記事の選定、メルマガ件名案9本とプレヘッダ案3本の提示、TEXT版HTMLファイルの生成までを一気通貫で行う。発見型メルマガ（第2弾・chibacari-discovery-mailmag）とは別物で、こちらは特集ページ1件に紐づく複数求人をまとめて紹介する特集形式。
---

# /mailmaga-tokushu_v2：特集メルマガ作成（自動モード・TEXT版）

特集ページURLとIDを指定するだけで、TEXT版ファイルを自動生成します。

## 使い方

```
/mailmaga-tokushu_v2 https://www.chibacari.com/career/advertisement/detail/?id=XXXX
ID: XXXX
```

## 実行手順

引数として渡された情報: $ARGUMENTS

### Step 1: 特集ページから求人情報を収集

#### 取得方法（必須）

- 特集ページと、掲載されている**全求人の詳細ページ**を、依頼当日にブラウザ（内蔵ブラウザ、またはChrome）で1ページずつ開き、ページの本文テキストをそのまま読み取る
- **WebFetchは求人情報・特集ページの取得に使わない**。過去に保存された古い版や、AIによる要約が返ることがあり、今のページにない内容が混ざるため
- ブラウザが使えない場合は、WebFetchで代用して進めない。作業を止めてユーザーに伝え、ブラウザを使える状態にしてもらうか、求人ページの本文を貼ってもらう
- 求人ごとに、開いた日時とページの「更新日」を控える（Step 7で報告する）
- 掲載が終了している求人、開けない求人があれば、件名案を出す前にユーザーに伝える

#### 収集する項目

$ARGUMENTS のURLと各求人の詳細ページから、以下を収集:
- テーマ名（ページのメインタイトル）
- 特集ページの導入文（タイトル直下にある、特集の趣旨を説明するリード文の全文。メルマガのリード文の要約元になるため必ず取得する）
- IDは $ARGUMENTS で指定された値をそのまま使用する
- 各求人ごとに：
  - 職種名
  - 会社名
  - キャッチフレーズ（引用文・コメント）
  - 仕事内容
  - 給与
  - 勤務地（都道府県・市区町村・町字まで。丁目・番地は不要）
  - 応募条件（必須の経験・資格・年齢など）
  - 詳細ページURL（相対パスは `https://www.chibacari.com` を補完）

#### 文面に使ってよい情報（必須）

- 当日開いたページの本文に、根拠になる記述があることだけを書く
- 「ノルマなし」「テレアポなし」「残業なし」「未経験OK」「転勤なし」などの条件は、**その求人のページに書かれている場合だけ**使う。職種名や「反響営業」などの言葉から推測して足さない
- 「 」で引用する言葉は、ページにある言葉をそのまま使う

---

### Step 2: UTMパラメータ設定

| 項目 | 値 |
|---|---|
| utm_source | email |
| utm_medium | newsletter |
| utm_campaign | ユーザー指定値をそのまま使用する |
| 求人リンク | utm_content=job_{求人ID}（求人ごとに個別ID） |
| コンテンツ記事 | utm_campaign={utm_campaign}_contents / utm_content=contents |
| おすすめ求人（レコ画像）ブロック | 対象外。詳細は「4. おすすめ求人（レコ画像）ブロック」を参照 |
| 自社採用告知枠 | utm_campaign=jisha_sales（固定） / utm_content={utm_campaign}（その回の指定値）。詳細は「6-2. 自社採用告知枠」を参照 |

※特集ページの「ID」（URLの `?id=XXXX`）と「utm_campaign」は別の値。utm_campaignはユーザーが依頼時に指定した値（例：`utm_campaign：385036`）をそのまま使用する。「{ID}b」のように特集ページIDから自動生成しない。
※utm_campaignの指定がユーザーから渡されていない場合は、値を推測せずユーザーに確認する。
※おすすめ求人（レコ画像）ブロックのレコ画像8本（`___recogazo_img1___`〜`8___`）には、上記utm_campaign（特集ID・`_contents`等）を一切付与しない。Silveregg側の`cust=___user_id___`・`camp=newsletter`のみで計測するため、URLは固定のまま使用する。ブロック内の「AIおすすめ求人をもっと見る」リンクのみ、固定の`utm_campaign=mail_recommend`を使用する。
※IDはユーザー指定値をそのまま使用する（「tokushu_」などのプレフィックスは付けない）

---

### Step 3: コンテンツ記事の選定

以下の2つの取得元から候補を集める。

#### 取得元1: ちばキャリメディア（WordPress）

以下の2URLをWebFetchで順番に取得:

```
https://chibacaricorp.com/mediawp2/wp-json/wp/v2/posts?per_page=100&page=1&_fields=title,link,excerpt,date
https://chibacaricorp.com/mediawp2/wp-json/wp/v2/posts?per_page=100&page=2&_fields=title,link,excerpt,date
```

#### 取得元2: ちばキャリ転職ノウハウ

`https://www.chibacari.com/career/useful/knowhow/` をWebFetchで取得し、配下の記事リンク（`/career/useful/{6桁ID}/` 形式）をすべて抽出する。

- 記事に日付情報がないため、**URLの6桁IDが大きいほど新しい記事**とみなす（IDは連番で発行されている）
- IDの降順に並べ、**上位15件程度**だけを候補プールとする（古い記事は候補にしない）
- URLは `https://www.chibacari.com` を補完した絶対URLにする

#### 選定とユーザー確認

両方の取得元を合わせて、テーマに最も関連性が高い記事を2件選定する（取得元はどちらでも、混在してもよい）。記事一覧の取得はWebFetchでよいが、選定した各記事の本文は必ずブラウザで開いて読む。各記事URLをブラウザで取得して以下を抽出:
- 記事タイトル（正確なもの）
- 記事概要（冒頭2〜3文、HTMLタグを除いたテキスト、100〜150文字程度）
- 記事URL（取得元1は `chibacaricorp.com/mediawp2/`、取得元2は `www.chibacari.com/career/useful/` のURLをそのまま使用）

**選定後、2件の記事タイトルとURLをユーザーに提示し、使用する1件を選んでもらう。**
選定に悩んだ場合は3件に絞ってユーザーに提示し、使用する1件を選んでもらう。
「別の記事を使いたい」場合はURLを指定してもらい、記事情報を再取得する。

※取得元1（WordPress）がアクセスエラー（robots.txt取得失敗等）で利用できない場合は、取得元2のみで候補を選定してよい。その旨をユーザーへの提示時に一言添える。

---

### Step 4: 件名案の提示

#### 4-1. フックの棚卸し（件名を書く前に必ず行う）

Step 1で収集した求人情報から、「読者が思わず反応する具体的な事実」をすべて書き出す：

- **数字**：月給◯万円、時給◯円、年間休日◯日、残業月◯時間、◯時退社、週◯日勤務、賞与◯ヶ月分
- **条件**：未経験OK、資格不要、土日休み、在宅あり、車通勤OK、面接1回、履歴書不要
- **地名**：市区町村レベルの地名（「自分の生活圏だ」と思わせる。「千葉県内」より「船橋」「柏」）
- **意外性**：常識とのギャップがある事実（「工場なのに冷暖房完備」「事務なのに服装自由」など）
- **キャッチフレーズ**：求人ページの引用文で心に引っかかるもの

棚卸しした事実を次の2つに分類する：

- **全体フック**：全求人（または過半数）に当てはまる事実（例：全件未経験OK・転勤なし、掲載エリアの広がり、職種の幅、テーマが指す働き方）→ **件名に使えるのはこれだけ**
- **個別フック**：1つの求人にしか当てはまらない事実（特定の給与額・休日数・キャッチフレーズなど）→ **件名には使わない**（リード文や本文の求人紹介で活かす）

全体フックの中から最も強いもの3〜5個を選び、それを軸に件名を作る。テーマ名をそのまま件名にしない。

#### 4-2. 件名の共通ルール（全パターン必須）

- **特集全体を指す件名にする（最重要）**：これは複数求人の特集メルマガなので、**1つの求人にしか該当しない事実は件名に使わない**。「〜も」「〜など」で一例として添えるのも不可
  - NG：「月給27万7440円〜。船橋で道をつくる仕事です」（1求人のみを指し、全求人がこの給与だと誤解される）
  - NG：「月給27万の道づくりも。体を動かす10求人」（一例提示でも読者はその条件を期待して開く）
  - OK：「未経験OK・転勤なしの正社員だけを集めました」（全件に当てはまる事実）
- **件数・「全◯件」「◯求人すべて」は件名に入れない**：無粋になる。共通条件は「〜だけを集めました」「どれも〜」など自然な言い回しで伝える
- **数字・条件は全求人に当てはまるものだけ使う**：複数求人に共通する傾向を使う場合も、実態より広く見せない（「9件中7件」を「全件」と言わない）
- **冒頭15文字に一番強いフックを置く**（スマホの受信箱では冒頭しか表示されない。「千葉市内の求人のご案内…」のような前置きで冒頭を消費しない）
- **抽象語・あいまい語は禁止**：「魅力的な求人」「人気のお仕事」「ご案内します」「ご紹介します」「〜特集」「おすすめ」「厳選」など、どのメルマガにも書ける言葉は使わない
- **実在する求人の事実だけを使う**（誇張・創作はしない。本文を読めば必ず回収できること）
- **誰に向けた求人かが一読で伝わる**こと（職種・働き方・エリアのいずれかが具体的にわかる）
- 20〜32文字程度
- 9本はすべて切り口（使うフック）を変える

#### 4-3. 3パターン×3本、計9本を作成

##### 【数字・条件パターン】（3本）
- 全求人に共通する数字・条件（未経験OK、転勤なし、月給◯万円以上、エリアの広がりなど）を**冒頭に**置き、特集全体の内容で着地させる
- 全求人に共通する強い数字がない場合は、条件やエリア（「浦安から君津まで」など）に置き換える
- 例：「未経験OK・月給25万円以上だけを集めました」「転勤なしの正社員で、千葉で黙々と働く仕事」

##### 【共感・自分ごとパターン】（3本）
- 読者のいまの状況・本音を一言で言い当て、その答えが特集の中にあることを見せる
- 「〜な方へ」「〜、ありませんか」「〜したい人向け」など語りかけ調
- 特集テーマ自体が「誰向けか」を言っているので、このパターンはテーマ全体と自然に噛み合う
- 例：「座りっぱなしが退屈な方へ。外で体を動かす仕事です」「『家から近い』を最優先にした転職、アリです」

##### 【意外性・好奇心パターン】（3本）
- 「え、どういうこと？」と続きが気になる引きを、**特集全体の切り口**から作る
- 使える技法：職種を複数並べて共通点で引く（「鋼管、造園、酒蔵。共通点は〜」）、テーマの意外性を言い切る、集め方自体を見せる（「〜という条件だけで集めてみました」）
- 個別求人にしか当てはまらない事実は使わない
- 釣りタイトルにはしない（本文で必ず回収できる事実ベース）
- 例：「鋼管、造園、酒蔵。共通点は『話さなくていい』」「『静かな職場』という条件だけで集めてみました」

#### 4-4. セルフチェック（提示前に必ず実施）

9本それぞれについて以下を確認し、**1つでも×があれば作り直してから**提示する：

- [ ] **特集全体を指す件名か**（1つの求人にしか該当しない事実を使っていないか。「〜も」「〜など」の一例提示も不可）
- [ ] **数字・条件の誤解がないか**（全求人に当てはまらない数字・条件が入っていないか）
- [ ] **件数表現が入っていないか**（「全◯件」「◯求人すべて」「◯件」は使わない）
- [ ] 具体的な事実（数字・地名・条件のいずれか）が入っているか
- [ ] 冒頭15文字だけを読んでも興味を引くか
- [ ] 誰向けの求人かが伝わるか
- [ ] 開かないと得られない情報が予告されているか（読んだだけで完結する件名はNG）
- [ ] 他社のメルマガにコピペしても成立してしまう汎用文になっていないか

#### 4-5. 提示フォーマット

```
📧 メルマガ件名案（9本）

【数字インパクトパターン】
① （案1）
② （案2）
③ （案3）

【共感・自分ごとパターン】
④ （案4）
⑤ （案5）
⑥ （案6）

【意外性・好奇心パターン】
⑦ （案7）
⑧ （案8）
⑨ （案9）

番号で選んでください。修正したい場合はそのままお伝えください。
```

---

### Step 5: プレヘッダ案の提示

件名が決まった後に行う。プレヘッダは、受信箱で件名の下（または横）に表示されるテキスト。HTMLにプレヘッダを入れないと、本文の先頭にある「こんにちは。ちばキャリ編集部の花見川です。」がそのまま表示され、開封を後押しする情報を伝えられない。

#### 5-1. プレヘッダの役割

- **件名の続き・補足として読める一文にする**：件名で引いた興味に、「開くと何があるか」を足す
- **件名と同じ内容を繰り返さない**：件名で使ったフックとは別の全体フック（Step 4-1の棚卸し）を使う

#### 5-2. ルール（件名の共通ルールを引き継ぐ）

- **特集全体を指す内容にする**：1つの求人にしか当てはまらない事実は使わない（「〜も」「〜など」の一例提示も不可）
- **件数表現は入れない**（「全◯件」「◯求人すべて」「◯件」）
- **抽象語・あいまい語は禁止**（「魅力的な求人」「ご紹介します」「おすすめ」「厳選」など）
- **当たり前すぎる条件は使わない**：ちばキャリの求人として読者が前提にしている情報（勤務地が千葉県・正社員・社会保険完備・交通費支給・取材者の声がある）は開封を後押しする情報にならない
- **実在する求人・特集ページの事実だけを使う**（誇張・創作はしない）
- 30〜50文字程度。受信箱では後半が切れることがあるため、**一番伝えたいことを前半に置く**
- 「こんにちは」「ちばキャリ編集部です」などの挨拶・名乗りは入れない（受信箱で差出人名と重なり、情報量を消費するだけ）

#### 5-3. 3案を作成

決定した件名に合わせて、切り口の違う3案を作る：

- **案A：中身の予告型**：開くと何があるか（職種の幅・エリア・働き方）を具体的に示す
- **案B：条件の補足型**：件名で使わなかった全体共通の条件（未経験OK・転勤なし・土日休みなど）を足す
- **案C：読者への語りかけ型**：特集の導入文が想定している読者の状況に寄り添い、「自分向けだ」と思わせる

#### 5-4. セルフチェック（提示前に必ず実施）

3案それぞれについて以下を確認し、**1つでも×があれば作り直してから**提示する：

- [ ] 決定した件名と並べて読んだとき、同じことを繰り返していないか
- [ ] 特集全体に当てはまる事実だけか（1求人だけの事実・件数表現が入っていないか）
- [ ] 前半だけ読んでも意味が通じるか
- [ ] 抽象語・挨拶・名乗りが入っていないか
- [ ] 当たり前すぎる条件（勤務地が千葉県・正社員・社会保険完備・交通費支給・取材者の声がある）を使っていないか

#### 5-5. 提示フォーマット

```
📨 プレヘッダ案（3本）
件名：{決定した件名}

A（中身の予告）：（案A）
B（条件の補足）：（案B）
C（語りかけ）　：（案C）

記号で選んでください。修正したい場合はそのままお伝えください。
```

#### 5-6. HTMLへの埋め込み（必須）

選ばれたプレヘッダは、`<body>`の直後（メール本体のテーブルより前）に、画面には表示されない要素として埋め込む。プレヘッダの直後に「ゼロ幅の空白」を並べ、本文の宛名・挨拶がプレヘッダに続けて受信箱に表示されないようにする。

```html
<body>
  <div style="display:none;font-size:1px;color:#ffffff;line-height:1px;max-height:0px;max-width:0px;opacity:0;overflow:hidden;mso-hide:all;">{プレヘッダ}</div>
  <div style="display:none;font-size:1px;line-height:1px;max-height:0px;max-width:0px;opacity:0;overflow:hidden;mso-hide:all;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</div>
  （以下、メール本体のテーブル）
```

- プレヘッダ文の中に差し込みタグは使わない
- `{プレヘッダ}` 内の `&` `<` `>` はHTMLエスケープする

---

### Step 6: ファイルを生成（TEXT版）

- ファイル名: `mailmaga_{ID}TEXT.html`
- 完成したHTMLファイルをチャット上のファイルとして出力し、ユーザーがダウンロードして手元のPCに保存できる形にする（ローカルパスへの直接書き込みは行わない）

---

## デザイン：TEXT版（テキストリスト型）

### ダークモード対応＋レスポンシブ余白（必須）
```html
<meta name="color-scheme" content="light only">
<meta name="supported-color-schemes" content="light">
<style>
  :root { color-scheme: light only; }
  body { color-scheme: light only !important; background-color: #ffffff !important; -webkit-text-size-adjust: 100%; text-size-adjust: 100%; }
  @media (prefers-color-scheme: dark) {
    body { background-color: #ffffff !important; }
    table { background-color: inherit !important; }
    td { background-color: inherit !important; color: inherit !important; }
    p, h1, h2, h3, span, a { color: inherit !important; }
  }
  @media screen and (max-width: 600px) {
    .sp-hdr  { padding-left: 24px !important; padding-right: 24px !important; }
    .sp-card { padding-left: 14px !important; padding-right: 14px !important; }
    .reco-col { display: block !important; width: 100% !important; padding-left: 0 !important; padding-right: 0 !important; }
  }
  @media screen and (min-width: 601px) {
    .sp-outer { padding-left: 32px !important; padding-right: 32px !important; }
  }
</style>
```

### CSSカラー
- 番号: #888888
- 職種名: #222222
- 本文: #444444
- 給与・勤務地・条件: #555555
- リンク・セクションラベル: #0858a8
- 区切り線: #e5e5e5
- 免責・フッターテキスト: #999999

### フォントサイズ（読みやすさ優先。これより小さくしない）
- 宛名・リード文・本文（仕事内容の要約）・給与・勤務地・条件・結び: **16px**
- 職種名: **18px**（bold）
- 求人の番号: 14px
- セクションラベル（後述）: 13px（bold）
- 免責・フッターテキスト: 13px
- 自社採用告知枠: 見出し15px（bold）／本文・リンク14px（本文より控えめ、フッターより大きく）
- 行間はline-height: 1.7前後を維持する

### セクションラベル（必須・迷子防止）

メールは上から下へ性質の異なるパート（挨拶→求人リスト→レコ画像→コンテンツ記事→結び→フッター）が連続するため、パートの境目に何の合図もないと、スクロール中に「今どこを読んでいるか」が分からなくなる。区切り線（1px）だけでは弱く、本文と同じ文字サイズ・色の導入文だけでも読者の目には地の文にしか見えない。

そのため、**求人リスト・おすすめ求人（レコ画像）ブロック・コンテンツパートの先頭には、必ず小さな見出しラベルを入れる**：

```html
<p style="margin:0 0 10px;font-size:13px;font-weight:bold;color:#0858a8;letter-spacing:0.05em;">{ラベル文言}</p>
```

- 求人リストの先頭（1件目の求人番号の直前）：「ピックアップ求人」
- おすすめ求人（レコ画像）ブロックの先頭（導入文の直前）：「おすすめ求人」
- コンテンツパートの先頭（導入文の直前）：「関連記事」
- 結び・フッターは、慣習的に「最後の挨拶」「配信元情報」と分かるため、ラベル不要
- ラベルはボタンや背景色ボックスにしない。本文リンクと同じ色（#0858a8）を流用し、サイズと太字だけで差をつける（浮きすぎず、広告っぽくならないため）
- ラベル文言は変更してよいが、体言止めの短い名詞（2〜6文字程度）に統一する

### 構成

1. **宛名・リード文**（以下のフォーマットに従う）
   - 「こんにちは。ちばキャリ編集部の花見川です。」
   - 「「{特集タイトル}」の求人をお届けします。{特徴の要約}です。」
     - {特集タイトル}：Step 1で収集したテーマ名（特集ページのメインタイトル）をカギ括弧付きでそのまま使う
     - {特徴の要約}：Step 1で収集した**特集ページの導入文を要約**して入れる（1〜2文）
       - 職種名の列挙ではなく、導入文が語っている「誰に向けた特集か」「どんな切り口・背景か」を要約する
       - 求職者が「自分のことだ」と興味を持つ表現にまとめる（導入文にある問いかけや背景事情を活かす）
       - 販促ワードは使わない
   - 「気になる求人を、リンクからご確認ください！」

2. **求人リスト**（件数分、01〜順番に）
   - 各求人は `border-top: 1px solid #e5e5e5` で区切り、padding:24px 32px（求人1件ごとの余白はこれ以上広げない。広げるのは「パートの境目」であって、求人1件ずつの間ではない）
   - **1件目の求人カードの先頭にだけ**、セクションラベル「ピックアップ求人」を入れる（2件目以降には入れない）
   - 番号（14px、#888888）
   - 職種名（18px、bold、#222222）
   - 会社名（16px、#555555、職種名の直下に別行で表示。Step 1で収集した会社名をそのまま使う。省略しない）
   - 仕事内容の要約（16px、#444444）
   - 給与・勤務地・応募条件（16px、#555555）
   - 「求人詳細を見る →」テキストリンク（#0858a8、GA4付きURL）

   ```html
   <tr>
     <td class="sp-card" style="border-top:1px solid #e5e5e5;padding:24px 32px;">
       <p style="margin:0 0 10px;font-size:13px;font-weight:bold;color:#0858a8;letter-spacing:0.05em;">ピックアップ求人</p>
       <p style="margin:0 0 8px;font-size:14px;color:#888888;">01</p>
       <p style="margin:0 0 4px;font-size:18px;font-weight:bold;color:#222222;line-height:1.5;">{職種名}</p>
       <p style="margin:0 0 12px;font-size:16px;color:#555555;line-height:1.6;">{会社名}</p>
       <p style="margin:0 0 12px;font-size:16px;color:#444444;line-height:1.7;">{仕事内容の要約}</p>
       <p style="margin:0 0 16px;font-size:16px;color:#555555;line-height:1.7;">{給与}｜{勤務地}</p>
       <p style="margin:0;"><a href="{GA4付き求人URL}" style="color:#0858a8;font-size:16px;text-decoration:none;">求人詳細を見る →</a></p>
     </td>
   </tr>
   ```
   2件目以降は同じ構造で、先頭のラベル`<p>`だけを省く。

3. **免責テキスト**（最終求人の後、`border-top`と`border-bottom`の両方で挟む。パートの境目として、周囲より広めの余白 padding:28px 32px を取る）
   ```html
   <tr>
     <td class="sp-card" style="border-top:1px solid #e5e5e5;border-bottom:1px solid #e5e5e5;padding:28px 32px;">
       <p style="margin:0;font-size:13px;color:#999999;line-height:1.7;">※ご覧いただくタイミングによっては、掲載終了や変更している場合もございます。詳細は求人情報をご覧ください。</p>
     </td>
   </tr>
   ```

4. **おすすめ求人（レコ画像）ブロック**（求人リストの直後・免責テキストの後、コンテンツパートの前に配置。応募CVが目的のため、離脱ポイントのコンテンツより手前に置く。パートの境目として padding:30px 32px を取る）
   ```html
   <tr>
     <td style="border-top:1px solid #e5e5e5;padding:30px 32px;">
       <p style="margin:0 0 10px;font-size:13px;font-weight:bold;color:#0858a8;letter-spacing:0.05em;">おすすめ求人</p>
       <p style="margin:0 0 16px;font-size:16px;color:#444444;line-height:1.7;">あなたのご利用状況をもとに、おすすめの求人をご紹介します！</p>

       <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="border-collapse:collapse;">
         <tr>
           <td class="reco-col" width="50%" valign="top" style="padding:0 6px 16px 0;">
             <a href="https://chibacari-recogazo.silveregg.net/click?merch=chibacari&camp=newsletter&cust=___user_id___&spec=rcgzbbbo01&pos=1&default_url=https://www.chibacari.com/career/job/recommend/">___recogazo_img1___</a>
           </td>
           <td class="reco-col" width="50%" valign="top" style="padding:0 0 16px 6px;">
             <a href="https://chibacari-recogazo.silveregg.net/click?merch=chibacari&camp=newsletter&cust=___user_id___&spec=rcgzbbbo01&pos=2&default_url=https://www.chibacari.com/career/job/recommend/">___recogazo_img2___</a>
           </td>
         </tr>
         <tr>
           <td class="reco-col" width="50%" valign="top" style="padding:0 6px 16px 0;">
             <a href="https://chibacari-recogazo.silveregg.net/click?merch=chibacari&camp=newsletter&cust=___user_id___&spec=rcgzbbbo01&pos=3&default_url=https://www.chibacari.com/career/job/recommend/">___recogazo_img3___</a>
           </td>
           <td class="reco-col" width="50%" valign="top" style="padding:0 0 16px 6px;">
             <a href="https://chibacari-recogazo.silveregg.net/click?merch=chibacari&camp=newsletter&cust=___user_id___&spec=rcgzbbbo01&pos=4&default_url=https://www.chibacari.com/career/job/recommend/">___recogazo_img4___</a>
           </td>
         </tr>
         <tr>
           <td class="reco-col" width="50%" valign="top" style="padding:0 6px 16px 0;">
             <a href="https://chibacari-recogazo.silveregg.net/click?merch=chibacari&camp=newsletter&cust=___user_id___&spec=rcgzbbbo01&pos=5&default_url=https://www.chibacari.com/career/job/recommend/">___recogazo_img5___</a>
           </td>
           <td class="reco-col" width="50%" valign="top" style="padding:0 0 16px 6px;">
             <a href="https://chibacari-recogazo.silveregg.net/click?merch=chibacari&camp=newsletter&cust=___user_id___&spec=rcgzbbbo01&pos=6&default_url=https://www.chibacari.com/career/job/recommend/">___recogazo_img6___</a>
           </td>
         </tr>
         <tr>
           <td class="reco-col" width="50%" valign="top" style="padding:0 6px 0 0;">
             <a href="https://chibacari-recogazo.silveregg.net/click?merch=chibacari&camp=newsletter&cust=___user_id___&spec=rcgzbbbo01&pos=7&default_url=https://www.chibacari.com/career/job/recommend/">___recogazo_img7___</a>
           </td>
           <td class="reco-col" width="50%" valign="top" style="padding:0 0 0 6px;">
             <a href="https://chibacari-recogazo.silveregg.net/click?merch=chibacari&camp=newsletter&cust=___user_id___&spec=rcgzbbbo01&pos=8&default_url=https://www.chibacari.com/career/job/recommend/">___recogazo_img8___</a>
           </td>
         </tr>
       </table>

       <p style="margin:28px 0 0;text-align:center;">
         <a href="https://www.chibacari.com/career/job/recommend/?utm_source=email&utm_medium=newsletter&utm_campaign=mail_recommend" style="display:inline-block;background-color:#eef5fb;color:#0858a8;font-size:16px;font-weight:bold;text-decoration:none;padding:12px 26px;border-radius:6px;">AIおすすめ求人をもっと見る →</a>
       </p>
     </td>
   </tr>
   ```
   - `___recogazo_img1___`〜`___recogazo_img8___`は、table構成で2列×4行に組む（`reco-col`クラスを付けた`<td width="50%">`を左右に並べる）
   - **PC幅では2列表示、スマホ幅（600px以下）では1列に積む**：`reco-col`クラスに対し、共通の`<style>`ブロック内の`@media screen and (max-width: 600px)`で`display:block !important; width:100% !important;`を適用し、モバイルで縦1列に折り返す（tableの`<td>`にwidth/paddingを直接指定するのは、メディアクエリ非対応クライアント＝PC側での2列表示をデフォルトの安全なレイアウトとして担保するため）
   - **レコ画像の8本のリンクには、特集メルマガ側のutm_campaign（ID・`_contents`等）を絶対に付与しない**。`cust=___user_id___`と`camp=newsletter`のみで完結しているURLをそのまま使う（Silveregg側で計測するため）
   - 「AIおすすめ求人をもっと見る」は上記の固定URL（`utm_campaign=mail_recommend`）をそのまま使う。特集ごとの値に差し替えない
   - CTAはボタン化しない（塗りボタンは他のCTAと質感が変わり、広告っぽさが出るため避ける）。ただし単なるテキストリンクだと視認性が弱いという指摘を踏まえ、`display:inline-block`＋薄い背景色（#eef5fb）＋角丸（border-radius:6px）程度のソフトなハイライトは付ける。彩度の高い塗りボタンにはしない

5. **コンテンツパート**（白背景・装飾なし。パートの境目として padding:30px 32px を取る）
   - セクションラベル「関連記事」（先頭）
   - 導入文（テキスト調）
   - 記事タイトル（bold）
   - 記事概要テキスト
   - 「記事を読む →」テキストリンク（#0858a8、GA4付きURL）
   - 区切り線（`border-top: 1px solid #e5e5e5`）

   ```html
   <tr>
     <td class="sp-card" style="border-top:1px solid #e5e5e5;padding:30px 32px;">
       <p style="margin:0 0 10px;font-size:13px;font-weight:bold;color:#0858a8;letter-spacing:0.05em;">関連記事</p>
       <p style="margin:0 0 16px;font-size:16px;color:#444444;line-height:1.7;">最後に、今回の特集にあわせてご紹介したいコンテンツがあります。</p>
       <p style="margin:0 0 8px;font-size:16px;font-weight:bold;color:#222222;line-height:1.6;">{記事タイトル}</p>
       <p style="margin:0 0 16px;font-size:16px;color:#444444;line-height:1.7;">{記事概要}</p>
       <p style="margin:0;"><a href="{GA4付き記事URL}" style="color:#0858a8;font-size:16px;text-decoration:none;">記事を読む →</a></p>
     </td>
   </tr>
   ```

6. **結び**（パートの境目として padding:30px 32px を取る）
   - 「（雑談テキスト）」は、冒頭で名乗った花見川個人（一人称「私」）の人柄がにじむ一言として、その回の特集内容や季節・時期に軽く触れながら新たに書き起こす
   - 「働く人の目線に立つとどう見えるか」を大事にする視点、地元・千葉への愛着、企業や仕事に対する素直な驚き・ワクワク感が自然ににじむ、親しみやすく日記的な「〜ました」「〜と思います」調のトーンにする
   - 特定の日付・場所・出来事を断定的に書いた具体的なエピソード（「今日〇〇へ行きました」等）は、花見川さん本人からその都度もらった実際の内容がない限り創作しない。人柄がにじむ範囲の一般的な雑感にとどめる
   - ちばキャリトップページ（https://www.chibacari.com/career/）に掲載されている花見川さんのコメントは、あくまで人柄・語り口をつかむための参考資料であり、その回のメルマガ内容とは無関係なことが多いため、内容をそのまま結びに転用したり要約して差し込んだりはしない
   - 販促・宣伝っぽい言い回しは避ける（あくまで個人の雑感として書く）
   - 署名は引き続き「ちばキャリ編集部」のままとし、花見川個人の名前には変更しない
   ```html
   <tr>
     <td style="border-top:1px solid #e5e5e5;padding:30px 32px;">
       <p style="margin:0 0 12px;font-size:16px;color:#444444;">（雑談テキスト）</p>
       <p style="margin:0;font-size:16px;color:#444444;">ちばキャリ編集部</p>
     </td>
   </tr>
   ```

6-2. **自社採用告知枠**（結びの直後、フッターの区切り線の前。毎回必ず入れる）

   株式会社千葉キャリ（ちばキャリ運営会社）の自社採用の告知。「目立ちすぎず、埋もれすぎず」を狙い、薄いグレー背景の枠に本文より一回り小さい文字で置く。求人リスト・おすすめ求人より目立たせない。

   **文言（確定済み。変更・言い換え・要約をしない）:**
   - 見出し：このメルマガを届けている私たちと、働きませんか｜採用支援営業
   - 本文1：「ちばキャリ」に求人を載せる千葉の企業へ、採用の提案をする仕事です。
   - 本文2：提案して終わりではなく、一緒に悩んで、喜んで。
   - 本文3：新規のテレアポはなし。入社後半年は先輩に同行するので、業界未経験でもご安心ください。
   - リンク：募集内容を見る →

   **HTML（`{utm_campaign}` だけをその回の指定値に置き換える。それ以外は一字一句そのまま使う）:**
   ```html
   <tr>
     <td class="sp-hdr" style="padding:0 32px 30px;">
       <div style="background-color:#f5f5f5;border-radius:8px;padding:18px 20px;">
         <p style="margin:0 0 8px;font-size:15px;font-weight:bold;color:#444444;line-height:1.6;">このメルマガを届けている私たちと、働きませんか｜採用支援営業</p>
         <p style="margin:0 0 12px;font-size:14px;color:#555555;line-height:1.8;">「ちばキャリ」に求人を載せる千葉の企業へ、採用の提案をする仕事です。<br>提案して終わりではなく、<span style="white-space:nowrap;">一緒に悩んで、喜んで。</span><br>新規のテレアポはなし。入社後半年は先輩に同行するので、業界未経験でもご安心ください。</p>
         <p style="margin:0;font-size:14px;line-height:1.6;"><a href="https://www.chibacari.com/career/job/detail/?id=20231241&utm_source=email&utm_medium=newsletter&utm_campaign=jisha_sales&utm_content={utm_campaign}" style="color:#0858a8;text-decoration:none;">募集内容を見る →</a></p>
       </div>
     </td>
   </tr>
   ```
   - 背景色は`<table>`/`<td>`ではなく`<div>`に付ける（ダークモード用CSSが`table`/`td`の背景色を`inherit`で打ち消すため、`td`に付けると枠が消える）
   - 「一緒に悩んで、喜んで。」は`white-space:nowrap`で途中改行を防ぐ（スマホ幅で「喜ん／で。」と割れて決めフレーズが崩れるため）
   - 自社採用の`utm_campaign`は特集ごとの値にしない（`jisha_sales`固定。全配信の告知クリックを1本で集計し、回ごとの差は`utm_content`で見る）
   - セクションラベル（「ピックアップ求人」等）は付けない。見出し行がその役割を兼ねる
   - 生成後、枠内に`{utm_campaign}`が残っていないか確認する
   - 掲載終了の指示があるまで毎回入れる。終了するときはこの「6-2」節と、Step 2・フォントサイズ・完了報告の告知枠に関する行を削除する

7. **フッター**（区切り線後。パートの境目として padding:32px 32px 0 を取る）
   ```html
   <tr>
     <td class="sp-hdr" style="padding:32px 32px 0;border-top:1px solid #e5e5e5;">
       <p style="margin:18px 0 8px;font-size:13px;color:#888888;line-height:1.8;">
         メルマガの停止は、マイページ「登録情報」より<a href="https://www.chibacari.com/career/user/login/" style="color:#888888;text-decoration:underline;">お手続き</a>ください。配信停止までは約1日お時間を頂戴します。<br>
         ご質問は<a href="https://tayori.com/q/chibacari-faq/" style="color:#888888;text-decoration:underline;">こちら</a>からご確認をお願いいたします。
       </p>
       <p style="margin:14px 0 0;font-size:13px;color:#888888;">
         ちばキャリ｜千葉県の求人・転職・就職サイト<br>
         <a href="https://www.chibacari.com/" style="color:#888888;text-decoration:underline;">https://www.chibacari.com/</a>
       </p>
     </td>
   </tr>
   ```

---

### Step 6-2: 納品前の照合（必須。終わるまでファイルを渡さない）

1. 特集ページ、全求人の詳細ページ、採用したコンテンツ記事を、ブラウザで**もう一度1ページずつ開き直す**（Step 1で読み取った内容を使い回さない）
2. 生成したHTMLの文面を1文ずつ、根拠になるページの記述と突き合わせる。対象は、件名、プレヘッダ、リード文、各求人の職種名・会社名・仕事内容・給与・勤務地・応募条件、記事タイトル・記事概要
3. 根拠の記述が見つからない文は、削除するかページの記述に合わせて直す。「たぶん合っている」で残さない
4. 直した場合はHTMLを生成し直し、直した文をもう一度照合する
5. 確認できていないことを「確認済み」と報告しない。「ユーザーが見比べてください」と確認を回さず、自分で照合を終えてから納品する
6. 修正依頼で求人や記事の文面を変えたときも、変えた文を同じ手順で照合する

---

### Step 7: 完了報告

- 照合結果の表（求人ごとに、ページを開いた日時・ページの更新日・一致／修正した箇所）

- TEXT版の保存先ファイルパス
- 決定したメルマガ件名
- 決定したプレヘッダ
- 付与したUTMパラメータの構成
- 採用したコンテンツ記事のタイトルとURL
- 自社採用告知枠を入れたこと、そのリンクのUTM（例：`utm_campaign=jisha_sales&utm_content=385036`）