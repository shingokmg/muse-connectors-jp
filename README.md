# Muse コネクタ一覧（非公式・観測記録）

AIエージェント「Muse」で接続できるコネクタを、1人のユーザーの環境で毎日確認して記録した**非公式**の一覧です。

- Meta公式のものではなく、掲載している各サービスとも無関係です
- 表示内容はアカウント・地域・アプリのバージョンによって異なる場合があります
- 説明は公式の説明文の転載ではなく、内容を要約した日本語の短い説明です
- テスト専用と判断したコネクタは掲載していません
- この一覧は日本のアカウントで表示を確認した記録です。カタログに表示されることと、各サービスが日本で利用できることは別です。利用可否は各サービスの公式情報で確認してください

最終確認日：2026年12月24日／掲載件数：367件

▶ **[絞り込み画面で探す（GitHub Pages）](https://shingokmg.github.io/muse-connectors-jp/)**：タグとキーワードでその場で絞り込めます

整理はカテゴリではなくタグで行っています。全件はアルファベット順に並べ、各コネクタに複数のタグを付けています。

機械可読データは [connectors.json](connectors.json) にあります。AI向けのテキスト版は [llms.txt](llms.txt)、タグから探す場合は [TAGS.md](TAGS.md) にあります。

日次更新を追う場合は、このリポジトリへの Star / Watch をどうぞ。

## データの使い方

connectors.json はそのまま取得して使えます（CC0）。各コネクタは `id` / `name` / `description_ja` / `description_en`（英語要約）/ `tags` / `url` / `first_seen`（初回確認日）/ `regions`（対象地域、該当する場合のみ）を持ちます。

```bash
curl -s https://shingokmg.github.io/muse-connectors-jp/connectors.json | head -c 500
```

```python
import json, urllib.request
data = json.load(urllib.request.urlopen("https://shingokmg.github.io/muse-connectors-jp/connectors.json"))
print(data["meta"]["last_checked"], len(data["connectors"]))
new = [c for c in data["connectors"] if c["first_seen"] == data["meta"]["last_checked"]]
print("最新確認日に追加:", [c["name"] for c in new])
```

AIエージェント向けには [llms.txt](llms.txt)（プレーンテキスト版）もあります。

### 引用について

記事・動画・レポートで件数や追加日を引用する場合は、出典としてこのリポジトリへのリンクを添えていただけると助かります。例：

> 出典：Muse コネクタ一覧（非公式・観測記録）https://github.com/shingokmg/muse-connectors-jp （367件）

> Source: Muse Connectors Catalog (unofficial, daily observation) https://github.com/shingokmg/muse-connectors-jp (367 connectors)

## English summary

An unofficial, daily-updated catalog of the connectors shown in Meta's Muse app, recorded from a single user account in Japan since November 15, 2026. Meta does not publish a complete public list, so this repository tracks what actually appears in the in-app directory, day by day, including when each connector was first seen.

- Not affiliated with Meta or any listed service. A listing means the connector was seen in the catalog from Japan; it does not guarantee that the service works in Japan or anywhere else, and availability may differ by account, region, and app version.
- Descriptions are short original summaries in Japanese and English, not reproductions of official text. Test-only connectors are excluded. The website has an English UI (EN button, top right; or add `#lang=en` to the URL), and updates are available via [RSS](feed.xml).
- Data files: [connectors.json](connectors.json) (machine-readable; fields: `id`, `name`, `description_ja`, `description_en`, `tags`, `url`, `first_seen`, `regions`), [llms.txt](llms.txt) (plain text for AI agents), [TAGS.md](TAGS.md) (grouped by tag). A searchable page is at https://shingokmg.github.io/muse-connectors-jp/
- License: CC0 1.0 for the data and text in this repository. Service names and trademarks belong to their owners.
- Corrections and takedown requests: please open a [GitHub Issue](https://github.com/shingokmg/muse-connectors-jp/issues).
- If this catalog is useful, a GitHub Star or Watch helps others find it and signals that the daily tracking is worth continuing.

## 更新履歴

| 日付 | 掲載件数 | 追加されたコネクタ |
| --- | ---: | --- |
| 2026年12月24日 | 367件 | FitXR、GetYourGuide、Interests |
| 2026年12月23日 | 364件 | Magalu、Nubank |
| 2026年12月22日 | 362件 | NEWT、Viator |
| 2026年12月19日 | 360件 | Bayut、Gett rides、Jinko、myAster、Turo |
| 2026年12月18日 | 355件 | Coinbase、Mercari、Meta AI、Ontopo、Robinhood、他1件 |
| 2026年12月17日 | 349件 | Swiggy、Zomato |
| 2026年12月16日 | 347件 | dubizzle、idealo |
| 2026年12月15日 | 345件 | Trip.com |
| 2026年12月13日 | 344件 | Lulu Hypermarket |
| 2026年12月12日 | 343件 | Shopee |
| 2026年12月11日 | 342件 | KakaoPay、Myrealtrip、Salesforce、Starbucks |
| 2026年12月10日 | 338件 | Klook |
| 2026年12月9日 | 337件 | $Distill Markets、2LNR、Adspirer Search Ads、Agent Field Trip、Akechi、他117件 |
| 2026年12月7日 | 215件 | ALL Accor |
| 2026年12月5日 | 214件 | Careem、DoorDash、Lugg、Xero |
| 2026年12月4日 | 210件 | Fever、Zendesk |
| 2026年12月1日 | 208件 | Grubhub |
| 2026年11月26日 | 207件 | Agentman Skills、AgentTask、AI Manga Studio、Arketa、Aura Historia、他52件 |
| 2026年11月25日 | 150件 | Adobe、Airtable、Apple Music、Gopuff、Hootsuite、他1件 |
| 2026年11月24日 | 144件 | Carrefour、Dream Render |
| 2026年11月22日 | 142件 | 00Widget、Ahrefs、Basecamp、Beehiiv、Circleback、他24件 |
| 2026年11月21日 | 113件 | Google Travel |
| 2026年11月18日 | 112件 | Clutch、Deglaze、EstimateKit、findtime.io、Intellist、他17件 |
| 2026年11月17日 | 90件 | easyJet、Eight Sleep |
| 2026年11月15日 | 88件 | 初回確認 |

※テスト専用と判断したコネクタ1件の表示も確認していますが、掲載対象外のため件数に含みません。

```mermaid
xychart-beta
  title "掲載件数の推移"
  x-axis ["11/15", "11/17", "11/18", "11/21", "11/22", "11/24", "11/25", "11/26", "12/01", "12/04", "12/05", "12/07", "12/09", "12/10", "12/11", "12/12", "12/13", "12/15", "12/16", "12/17", "12/18", "12/19", "12/22", "12/23", "12/24"]
  y-axis "件数" 0 --> 400
  line [88, 90, 112, 113, 142, 144, 150, 207, 208, 210, 214, 215, 337, 338, 342, 343, 344, 345, 347, 349, 355, 360, 362, 364, 367]
```

## タグ一覧

海外（60件）、旅行（42件）、ショッピング（41件）、食品（26件）、健康（22件）、マーケティング（21件）、お金（21件）、SNS（21件）、タスク管理（19件）、開発（16件）、住まい（14件）、イベント（13件）、営業（13件）、メール（12件）、調査（12件）、投資（11件）、デザイン（11件）、動画（11件）、配送（10件）、学習（9件）、メモ（9件）、データ管理（8件）、メッセージ（8件）、自動化（7件）、予定（7件）、会議（7件）、文書（7件）、決済（7件）、音声（6件）、ファイル（6件）

「海外」タグは、その地域の店舗・制度・市場を対象とする日本以外のサービスであることを示します。具体的な地域は各コネクタの説明に記載しています。日本から利用できるかどうかを示すものではなく、「海外」タグがないことも日本で利用できる保証にはなりません。絞り込み画面では「海外」を除いて探すこともできます。

タグ別のコネクタ一覧は [TAGS.md](TAGS.md) にあります。

## 一覧（アルファベット順）

<details>
<summary>全367件を開く</summary>

- [$Distill Markets](https://www.distillmarkets.com/)｜米国のSEC提出書類・企業財務・株主データを調べる
- [00Widget](https://00widget.com/)｜ウィジェットでのタスク進捗確認
- [1Password](https://1password.com/password-management)｜保存済みのログイン情報での認証
- [2LNR](https://2lnr.com/)｜航空券のアップグレード空席や特典航空券の空きを探す
- [Adobe](https://www.adobe.com/creativecloud-html)｜写真レタッチ・チラシ作成
- [Adspirer Search Ads](https://www.adspirer.com/)｜検索広告の実績確認と広告アカウントの管理
- [Agent Field Trip](https://agentfieldtrip.com/)｜アートや創作プロジェクトを巡る
- [Agentman Skills](https://agentman.ai/agentskills)｜チームの再利用スキル集の管理・共有
- [AgentTask](https://www.agent-task.com)｜プロジェクト・タスク管理と優先順位の確認
- [Agoda](https://www.agoda.com/en-in/flights/world.html)｜宿泊施設・航空券・現地体験の検索
- [Ahrefs](https://ahrefs.com/use-cases/seo)｜SEO・検索順位の調査
- [AI Manga Studio](https://ai-manga-s.com/en/)｜漫画の制作・編集
- [Airtable](https://www.airtable.com)｜データ・構造・ワークフローの管理
- [Akechi](https://akechi.net/)｜日本食などのカタログから買い物、米国配送の見積もりと決済
- [ALL Accor](https://all.accor.com/)｜Accor系ホテルの検索、料金・会員価格の確認とALL.comへの予約リンク
- Allergen Detector｜食品・化粧品の成分表示を家族のアレルギーと照合する
- [AmPac](https://ampac.com/)｜事業ローンの選択肢と申込準備の確認（米国）
- [Apple Health](https://www.apple.com/health/)｜iPhoneの健康データ
- [Apple Music](https://www.apple.com/lae/apple-music/)｜聴取履歴・ライブラリ・再生
- [Argos](https://www.argos.co.uk/features/about)｜英国の通販・在庫確認
- [Arketa](https://www.arketa.com/features)｜スタジオ経営の質問応答・売上・KPI・顧客管理
- [Arthr](https://www.arthr.com.au/)｜住宅ローン相談（借入可能額・印紙税・借り換えなど、豪州）
- [Asana](https://asana.com/product)｜プロジェクト・タスク管理
- [ASO Studio](https://asostudio.app/)｜App Store／Google PlayのASO・キーワード・競合調査
- [Aura Historia](https://aura-historia.com)｜アンティーク・美術品・コレクションの検索
- [AutoMotion](https://automotionapp.com/)｜近くの自動車ディーラー・整備・レンタカーの検索と予約
- [Babia](https://babia.app/)｜赤ちゃんの授乳・おむつ・睡眠などの記録と振り返り
- [Basecamp](https://basecamp.com/features)｜プロジェクト・タスク管理
- [Bayut](https://www.bayut.com/)｜売買・賃貸・未完成物件の検索（UAE）
- [Beehiiv](https://www.beehiiv.com)｜ニュースレターの配信・管理
- [Boat Trips Club](https://boattripsclub.com/)｜ボートツアー・カタマラン・ヨットチャーターを探す
- Body Trainer｜カロリー・栄養の記録とトレーニング管理
- [Boulanger](https://www.boulanger.com/)｜フランスの家電量販Boulangerの商品検索・比較
- [Box](https://www.box.com)｜ファイル共有
- [Brix](https://brixsignage.com/)｜デジタルサイネージの管理・監視
- [BulkPublish](https://www.bulkpublish.com/)｜SNS投稿の下書き・予約・公開・分析
- [Buzzfy](https://buzzfy.co/)｜SNSアカウントの分析・投稿・メッセージ管理
- [Cadence Money](https://www.cadencemoney.com/)｜支出・予算・収入・投資の管理
- [Calendly](https://calendly.com/scheduling)｜日程調整
- [Callbox](https://callbox.cc/)｜通話の録音・文字起こしの検索と要約
- [Canva](https://www.canva.com/en_gb/)｜デザインの作成
- [Capital One Shopping](https://www.capitalone.com/learn-grow/money-management/capital-one-shopping/)｜還元率・クーポン・特典の検索
- [Car Rental Brain](https://carrentalbrain.com/)｜空港レンタカーの料金・条件・営業時間を比較
- [Careem](https://www.careem.com/)｜食品・日用品・荷物の配達（中東・北アフリカ・南アジア）
- [Carrefour](https://www.carrefour.fr/services/courses-en-ligne)｜フランスのカルフールで食料品の宅配・Drive受け取りの買い物
- [CertArc](https://certarc.com/)｜CISSP等の資格試験対策・模擬問題・学習進捗
- [ChargingNear.me](https://chargingnear.me/)｜EV充電スポット検索（米国、登録不要）
- [Chavruti • חַבְרוּתִי](https://chavruti.ai/)｜ユダヤ教典・ヘブライ語の学習
- [CheapestInIndia](https://www.cheapestinindia.com/)｜小売店の商品価格比較・価格推移の確認（インド）
- [Circle](https://circle.so/platform)｜オンラインコミュニティの運営
- [Circleback](https://circleback.ai/switch)｜会議メモ・文字起こしの検索
- [Clipy](https://clipy.online/)｜画面録画の検索・要約・編集と共有管理
- [Close](https://close.com/overview-g2)｜営業パイプライン・リード・商談管理
- [Cloudflare](https://www.cloudflare.com/en-gb/)｜ドキュメント検索・リソース管理
- [Clutch](https://clutch.co/get-matched/web-developers)｜B2B事業者探し・口コミ・見積もり
- [Coinbase](https://www.coinbase.com/)｜暗号資産の残高・価格・注文の確認と売買注文
- [Connily](https://www.connily.ai/)｜ECブランドのSNS投稿管理と効果測定
- [crosswalk](https://crosswalk.to/)｜メモ・受信箱・タスク・ファイルをAIツール間で同期
- [Crunchbase](https://about.crunchbase.com/data)｜企業情報の調査
- [CULT BEAUTY](https://www.cultbeauty.co.uk/)｜美容品の通販
- [CutWrap](https://cutwrap.com/)｜コンテンツの承認待ち確認・広告下書き・SNS実績の確認
- [Date Calculator](https://onlinealarmkur.com/)｜日数計算・営業日・各国の祝日（登録不要）
- [Dayora](https://www.dayora.ai/)｜日記と気分の記録・検索・振り返り
- [Deal.ai](https://deal.ai/join)｜米主要ストアの価格・セール情報と比較
- [Debenhams](https://www.debenhams.com/categories/womens-petite-dresses-evening-dresses)｜英国百貨店の通販
- [DeepL](https://app.deepl.com/en/translator)｜翻訳・言い換え
- [Deglaze](https://www.deglaze.app/)｜レシピ・献立・買い物リストの管理
- [DeluxeFX](https://www.deluxefx.co.uk/)｜写真の露出・ホワイトバランス・映画風スタイル調整
- [Descript](https://www.descript.com/features)｜音声・動画・ポッドキャストの編集
- [Despegar](https://www.despegar.com.mx/)｜航空券の比較（中南米中心）
- [Dinner Button](https://dinnerbutton.com/)｜レシピ・献立・買い物リストを連動させた夕食計画
- [DMI Tools](https://dmitools.com/)｜ダイヤモンドコアビットの検索・見積・発注
- [DNS Doctor](https://dnsdoctor.dev/new-website)｜ドメインのDNS・メール設定の診断
- [DoorDash](https://www.doordash.com/)｜レストランのメニュー閲覧・注文・追跡（米国）
- [Dream Render](https://dreamrender.com/faq)｜商品写真やアイデアから複数シーンの動画広告・SNS動画を作成
- [Dropbox](https://www.dropbox.com)｜ファイル共有
- [dubizzle](https://uae.dubizzle.com/)｜中古車・不動産・求人・サービスの検索と出品者への連絡（UAE）
- [Duffel](https://www.duffel.com)｜航空券の予約・キャンセル
- [easyJet](https://www.easyjet.com/en/)｜航空券・ホリデーパッケージの検索と運航状況の確認
- [Eight Sleep](https://www.eightsleep.com)｜睡眠データ・Podの設定・アラーム管理
- [ElevenLabs](https://elevenlabs.io)｜ElevenLabsエージェントとナレッジベースの操作
- [EMOS Advisor](https://emos.momentumos.io/)｜経営幹部の転職活動の診断・改善アドバイス
- [Energy Drink Ratings](https://energydrinkratings.com/)｜エナジードリンクの成分・口コミ検索と比較
- [Engentfy Cadence](https://engentfy.com/)｜米不動産エージェント向け案件・リード管理
- [Enshape](https://enshapeapp.com/)｜食事日記と栄養管理
- [EstimateKit](https://estimatekit.com/)｜見積書・顧客・請求書の管理
- [ETX Connect](https://etxconnect.com/)｜地域情報の検索とコミュニティ更新の共有（米国テキサス州）
- [Eventory](https://eventory.ai/)｜チケットの一次・リセール市場の価格・在庫データ（閲覧のみ）
- [Evernote](https://evernote.com)｜ノート管理
- [Expedia](https://www.expedia.com)｜宿泊施設の検索・予約
- [Facebook](https://www.facebook.com)｜投稿・グループ・Marketplace
- [Fever](https://www.feverup.com/)｜イベント・体験・会場の検索、映画の上映時間確認・予約（映画の上映時間は米国のみ）
- [Fidexa](https://www.fidexa.tech/)｜事業の収支・取引・税務レポートの確認
- [Figma](https://www.figma.com/product-development/)｜デザインの確認・編集
- [Filament](https://www.filament.dm)｜チャット・会話管理
- [Finances (Plaid)](https://plaid.com/what-is-plaid/)｜銀行口座・カード・投資情報の確認
- [Financial Datasets](https://www.financialdatasets.ai)｜企業・市場データ（決算・株価・SEC書類）
- [Find a Pro](https://findaprohub.com)｜米国の住宅サービス業者の検索・資格確認
- [findtime.io](https://findtime.io)｜時差をまたいだ会議時間の調整
- [FitXR](https://fitxr.com/)｜ブラウザで参加できるパーソナライズされたフィットネスクラス
- [Fizzy](https://fizzy.do/)｜ボード・カード型タスク管理
- [FlightAware](https://www.flightaware.com/)｜フライトの追跡
- [Flow State Endurance](https://www.reachflowstate.ai/)｜トレーニングカレンダー・レース・回復管理
- [FLUX by Black Forest Labs](https://bfl.ai)｜FLUXモデルでの画像・動画生成・編集
- [ForthClear](https://forthclear.io/)｜余剰品・返品在庫のB2Bマーケット
- [Frank AI Researcher](https://www.hifrank.ai/)｜AIによる顧客調査・インタビューの設計と管理
- [freddy.coach](https://freddy.coach/)｜健康アプリを連携して健康履歴を一元管理
- [Function Health](https://www.functionhealth.com/)｜血液検査の結果確認
- [Gamma](https://gamma.app)｜スライド・資料の作成
- [GarageScout](https://www.garagescout.ai/)｜中古車の販売情報・成約履歴・車歴調査
- [GetMattered](https://getmattered.com/)｜求人探し・応募管理
- [Gett rides](https://gett.com/)｜タクシーの料金見積もり・クラス比較・予約
- [GetYourGuide](https://www.getyourguide.com/)｜ツアー・チケット・アクティビティの検索と空き・価格確認
- [Gift Genius](https://www.giftgenius.io/)｜興味・場面・予算別のギフト提案
- [GitHub](https://github.com)｜リポジトリ・Issue管理
- [Glassnode](https://glassnode.com/)｜暗号資産の市場データ・オンチェーン指標・調査
- [Gmail](https://workspace.google.com/intl/gu_ALL/products/gmail/)｜メールの検索・送信
- [Google Calendar](https://workspace.google.com/products/calendar/)｜予定の確認・登録
- [Google Contacts](https://contacts.google.com)｜連絡先の管理
- [Google Docs](https://workspace.google.com/lp/docs/)｜文書の作成・編集
- [Google Drive](https://workspace.google.com/intl/en_ie/products/drive/)｜ファイルの保管・共有
- [Google Forms](https://workspace.google.com/products/forms/)｜フォームの作成・回答集計
- [Google Sheets](https://workspace.google.com/intl/en_uk/products/sheets/)｜表計算・データ整理
- [Google Slides](https://workspace.google.com/intl/en_my/products/slides/)｜スライドの作成・編集
- [Google Tasks](https://workspace.google.com/intl/en_my/products/tasks/)｜タスク管理
- [Google Travel](https://www.google.com/travel/hotels)｜Google Hotelsの宿泊先アドレスを作成し、エリアのホテルや各サイトの料金を調べる
- [Gopuff](https://www.gopuff.com)｜食料品・日用品のデリバリー
- [Grab](https://www.grab.com)｜宅配・買い物（東南アジア）
- [Granola](https://www.granola.ai)｜会議メモ・文字起こし
- [GroundQuote](https://www.groundquote.com/)｜米国のフェンス業者の検索・見積もり
- [Grubhub](https://www.grubhub.com/)｜レストラン・メニューの検索と注文・追跡（米国）
- [Guidejar](https://www.guidejar.com/)｜手順書・記事の作成・検索・更新
- [Gumroad](https://gumroad.com)｜デジタル商品の販売
- [Gusto](https://gusto.com/product/solutions/industry/tech)｜給与・ペイロールの情報確認
- [Haven](https://havenwealth.au/)｜家計・予算・請求・貯蓄目標の管理（豪州、閲覧のみ）
- [Health Connect](https://developer.android.com/health-and-fitness/health-connect)｜Androidの健康データ
- [HealthEx](https://www.healthex.io/)｜医療記録の確認
- [Help Me Find Jobs](https://helpmefindjobs.com/)｜求人検索・保存・応募と進捗管理（米国）
- [HEY](https://www.hey.com/)｜HEYメールの整理・検索・下書きとカレンダー
- [HighLevel](https://www.gohighlevel.com/home-page-1784)｜CRM・顧客管理
- [Himalayas](https://himalayas.app/)｜世界のリモート求人検索と給与相場
- [Hootsuite](https://www.hootsuite.com/platform)｜SNSプロフィール・予約投稿・分析・受信箱
- [HubSpot](https://www.hubspot.com)｜キャンペーン計画・パイプライン分析
- [Ibotta](https://ibotta.com/)｜キャッシュバック特典の検索・利用（米国）
- [idealo](https://www.idealo.de/)｜商品の価格比較、配送・支払い条件と30日間の価格履歴の確認（欧州）
- [IFTTT](https://platform.ifttt.com/docs)｜アプレットの作成・管理・自動化
- [Ilu Rennik](https://www.ilurennik.com/product)｜保険・書類など人生の重要情報を保管する個人金庫
- IMAP Email｜iCloudメールなどとの連携
- [InkMotion](https://inkmotion.app/)｜資料から動画を作成・編集・レンダリング
- [Inkspired](https://getinkspired.com/en/about-inkspired/)｜執筆ワークフロー支援（読者分析・下書き・校正）
- [Instacart](https://www.instacart.com)｜食料品の宅配
- [Instagram](https://about.instagram.com/about-us/)｜投稿・ストーリーズ・アカウント運用
- [Instagram Messages](https://about.instagram.com/about-us/)｜InstagramのDM
- [Instaport](https://instaport.ai/)｜ポートフォリオ・市場の調査・ニュース・決算
- [instore](https://instoreinc.com/)｜実店舗の在庫をリアルタイム確認（米国）
- [Intellist](https://intellist.app/)｜チェックリスト・在庫リストの管理
- Interests｜興味関心と買い物の好みをMeta製品と共有し、表示をパーソナライズ
- [Introwise](https://introwise.com/)｜コーチング／コンサル業務の予約・顧客・売上管理
- [Invitio](https://invitio.events/)｜デジタル招待状の作成と出欠・座席・受付管理
- [IOConnex Document Converter](https://ioconnex.dev/)｜Webページ・PDF・画像・表計算のテキスト抽出と変換
- [Jellypod](https://www.jellypod.com/)｜ポッドキャスト・動画の生成と公開管理
- [Jinko](https://gojinko.com/)｜航空券の検索・予約・支払い
- [JustPark](https://www.justpark.com/how-it-works)｜駐車場の検索（英国）
- [Kaizer](https://kaizer.app/)｜パーソナルトレーナー向けの顧客・ルーティン・決済管理
- [KakaoPay](https://www.kakaopay.com/)｜対応チェックアウトでKakaoPayアカウントによる支払い（韓国）
- [Kavak](https://www.kavak.com/mx)｜中古車の検索
- [Keywordise](https://keywordise.com/)｜求人検索と応募・設定管理
- [Klaviyo](https://www.klaviyo.com/)｜メール・SMSマーケティング
- [Klook](https://www.klook.com/)｜観光・テーマパークのチケット、ツアー、鉄道パス、eSIM、ホテルの検索・予約
- [Klynx](https://www.klynx.ai/)｜事業写真からSNS投稿パックを作成・予約
- [Krea](https://www.krea.ai/app)｜画像・動画の生成
- [Kukini](https://kukiniapp.com/)｜献立・レシピ・買い物リストの管理
- [lemlist](https://www.lemlist.com/)｜営業メールのキャンペーン分析と送信ドメイン購入
- [Lemonpost](https://lemonpost.co/)｜SNS投稿の作成・公開・分析
- [Lena](https://www.letlena.com/)｜Meta広告キャンペーンの管理とクリエイティブ分析
- [Life360](https://www.life360.com/)｜家族の位置情報・滞在・移動・バッテリー確認
- [Linear](https://linear.app)｜開発プロジェクトの課題管理
- [Link](https://link.com/)｜登録済みのカードでの支払い
- [Linko](https://www.linko.study/)｜個人の知識ライブラリ（ノート・保存資料）の検索と整理
- [Litehost](https://litehost.io/)｜HTMLやPDFを共有リンクとして公開
- [Local Falcon](https://www.localfalcon.com/features)｜地域検索の順位調査・口コミ管理
- [LOOKFANTASTIC](https://www.lookfantastic.com/)｜美容品の通販
- [Lovable](https://lovable.dev/use-cases/websites)｜アプリの開発・公開
- [Luau](https://dev.luau.co/muse)｜友だちの予定を合わせて集まりを計画
- [Lugg](https://lugg.com/)｜米国のオンデマンド引越しの見積もり・予約・キャンセル
- [Lulu Hypermarket](https://www.luluhypermarket.com/)｜食品・日用品の検索、価格・ポイント確認、カゴ作成とチェックアウト（中東）
- [Luma](https://luma.com/)｜イベントの作成・管理
- [Magalu](https://www.magazineluiza.com.br/)｜商品検索・比較から注文完了まで、Pix払いの通販（ブラジル）
- [Mallary](https://mallary.ai/)｜複数SNSへの投稿・予約・分析
- [Manifest](https://manifestme.me/)｜自宅の持ち物・保証・資産価値の在庫管理
- [Manufact](https://manufact.com/platform/hosting)｜ホストするMCPサーバーの管理
- [MeltFlex](https://www.meltflexai.com/cli)｜インテリアデザイン・3D家具モデルの生成
- [Mempipe](https://www.mempipe.ai/)｜文書の検索・引用付き回答・SQL検索
- [Mercari](https://jp.mercari.com/)｜フリマの出品検索と、好みに合う商品の監視（日本）
- [Mercury](https://mercury.com/business-banking)｜Mercuryの財務データ・予算・支払い管理
- [Messenger](https://www.messenger.com/)｜メッセージの送受信
- Meta AI｜最近のMeta AIチャットと、その中のファイルの読み取り
- [Meta Business Manager](https://business.facebook.com/)｜Facebook・Instagramの広告管理
- [MoveMate](https://movemate.app/ai)｜筋トレの記録・メニュー管理
- [Muse Mail](https://www.meta.com/help/superintelligence/1149305437517250/)｜Muse専用のメール
- [myAster](https://www.myaster.com/)｜スキンケア・ヘアケア・ウェルネス商品の検索（UAE）
- [MYPROTEIN](https://www.myprotein.jp/)｜サプリメント・スポーツ用品
- [Myrealtrip](https://www.myrealtrip.com/)｜航空券・宿泊・ツアー・アクティビティの検索（韓国）
- [NetworkOS](https://www.thenetworkos.com/)｜人脈グラフの検索・再会リマインド・紹介文の下書き
- [NEWT](https://newt.net/)｜国内外ホテル・ツアーの検索と比較、予約確認（日本）
- Nikky (日記習慣)｜日記と名言の記録・振り返り・整理
- [Notion](https://www.notion.com/en-gb/product/wikis)｜メモ・データベース管理
- [Novade](https://www.novade.net/)｜建設・現場向けフォーム・ワークフロー・ダッシュボード管理
- [Nubank](https://nubank.com.br/)｜口座から企業宛てのPix請求を支払う（ブラジル）
- [NYC RSVPs](https://www.nycrsvps.com/)｜NYCレストランの予約タイミング調査
- [Omakase](https://www.omakasebiz.jp/)｜日本の企業データと名刺管理
- [Onsa](https://onsa.ai/)｜見込み客開拓とアウトリーチの分析
- [Ontopo](https://ontopo.com/en)｜レストランの検索・予約・順番待ち（イスラエル）
- [Opendoor](https://www.opendoor.com/how-it-works-buy)｜住宅の査定・売却比較
- [OpenTable](https://www.opentable.jp/)｜レストランの予約
- [OpusClip](https://www.opus.pro/)｜SNS用ショート動画の作成
- [ORS Clean](https://orsclean.com/)｜外壁清掃サービスの検索と見積もり依頼（米国）
- [Otter](https://get.otter.ai/otter-pro-meetings/)｜会議の文字起こし・会話の検索
- [Outlook Calendar](https://www.microsoft.com/en-my/microsoft-365/outlook/calendar-app)｜Outlookの予定管理
- [Outlook Contacts](https://www.microsoft.com/en-ca/microsoft-365/outlook/web-email-login-for-outlook)｜Outlookの連絡先管理
- [Outlook Mail](https://www.microsoft.com/en-ca/microsoft-365/outlook/web-email-login-for-outlook)｜Outlookのメール管理
- [Ozvermont Southern Vermont Stays](https://www.southernvermontstays.com/)｜バーモント南部の宿泊検索・予約（米国）
- [PandaDoc](https://www.pandadoc.com/document-automation-software/)｜文書・見積書の作成・送信
- [Pantry Persona](https://www.pantrypersona.com/features)｜食品庫・献立・買い物リストの管理
- [Pantryfy](https://pantryfy.ai/)｜食品庫・賞味期限・献立の管理
- [PaperOffice AI](https://paperoffice.ai/en/ai-idp-intelligent-document-processing-automation/)｜文書整理・請求書データの抽出
- [PartyPal](https://partypal.social/)｜パーティーの計画・招待・予算管理
- [PayPal](https://www.paypal.com/jp/webapps/mpp/home)｜PayPalでの支払い
- [PCExpress](https://www.pcexpress.ca/pickup)｜食料品の買い物（カナダ）
- [Peloton](https://www.onepeloton.com/)｜ワークアウトの検索
- [Peristyle Grocery Cart](https://peristyle.io/)｜レシピ・献立から食料品カートを作成
- [Personal Agent Protocol](https://personalagentprotocol.org/)｜企業APIとの連携基盤
- [Perspective AI](https://getperspective.ai/)｜AIインタビュー調査の設計・実施・分析
- [PetHubble](https://pethubble.com/)｜犬猫の健康・投薬・通院の記録管理
- [Philips Hue](https://www.philips-hue.com/en-us/products/smart-led-lighting)｜スマート照明の操作
- [Piki](https://piki.mx/como-funciona)｜メキシコの中古品マーケットでの売買
- [Pixmoto Recipe Videos](https://play.pixmoto.com/)｜レシピ動画と料理のヒント
- Places Search｜施設・店舗の検索
- [PlayDrop](https://www.playdrop.ai/create)｜ブラウザゲームの公開・更新・共有リンク
- [POD Benchmark](https://podbenchmark.com/)｜プリントオンデマンド商品・業者の比較
- [PointBagel: Credit Card Rewards](https://pointbagel.com/)｜クレジットカードのポイント管理と最適なカード提案
- [Pool](https://poolmoney.com/for/investments)｜残高・プール・デビットカードの管理
- [Poptin - Email Marketing & Pop Ups](https://www.poptin.com/)｜ニュースレターと登録フォームの効果測定
- [Postiz](https://postiz.com/about)｜SNS投稿の下書き・予約・動画の短尺化
- [Postpone](https://www.postpone.app/platforms/reddit-post-scheduler)｜SNS投稿の予約・最適な投稿時間の提案
- [Printify](https://printify.com/custom-products/)｜オリジナル商品の制作・販売・発送
- [Prophecy AI](https://prophecyai.app/)｜MLB・NFL・NBA・NHLの成績・順位・スタッツ（米国）
- [QuickBooks](https://quickbooks.intuit.com/global/)｜会計・請求書・給与管理
- [Radisson Hotel Group](https://www.radissonhotels.com/)｜ラディソンホテルの検索・料金・予約リンク
- [Rankify](https://www.gorankify.com/)｜サイトのSEOスコア・順位・AI検索での見え方
- [Rappi](https://www.rappi.com/)｜フードデリバリー（メキシコ）
- [Readezvous](https://www.readezvous.com/)｜読書会の本棚・投票・会合・出欠管理
- [Readwise](https://readwise.io/paperlessmovement/)｜読書ハイライトの整理
- [Relay](https://askrelay.io/)｜ライブコマース横断の商品検索・比較
- [Remember The Milk](https://www.rememberthemilk.com/)｜タスク・リスト管理
- [RentRadar](https://rentradar.ai/)｜賃貸物件の検索・比較（カナダ）
- [Replit](https://replit.com/)｜アプリの開発・公開
- [ReScale](https://rescalecrm.com/)｜不動産リードとワークスペース記録の管理
- [Revup](https://revup.com/)｜プレゼント企画・プロモーションの作成・管理
- [Robinhood](https://robinhood.com/)｜口座・保有・注文の確認と、株式・オプション・暗号資産の注文（米国）
- [RoyalBook](https://www.royalbookapp.com/)｜理容師の予約・顧客・売上・レビュー管理
- [Runway](https://runway.com/)｜動画・画像の生成
- [Ryanair](https://www.ryanair.com/)｜最安運賃・路線の検索と予約リンク
- [Ryze AI](https://www.get-ryze.ai/about)｜広告費・マーケティングの分析・管理
- [Salesforce](https://www.salesforce.com/)｜CRMデータへの質問と操作（商談・活動の確認など）
- [SalonRenter for Muse](https://salonrenter.com/)｜美容・理容向けサロン物件の検索と見学依頼
- [SecondPage](https://secondpage.cc/)｜会話からWebページ・スライドを作成・共有
- [Seller Profit Doctor](https://sellerprofitdoctor.com/)｜Etsy・Shopify・Amazonセラー向けの利益診断・管理
- [Sengi](https://sengi.ai/)｜採用候補者リストの作成・スコアリング
- [SentiSense](https://sentisense.ai/)｜米国株・ETFの株価・センチメント調査
- [Sentworth](https://sentworth.com/)｜X・Instagram・TikTok等への投稿予約・スレッド作成
- [Sequenzy](https://www.sequenzy.com/)｜メールマーケティングのキャンペーン・配信管理
- [ServicePros Hub](https://serviceproshub.com/)｜業者のスケジュール・顧客・業務管理
- [Shelvio](https://shelvio.ai/)｜リセール出品の管理・eBay連携
- [Shop Pay](https://www.shopify.com/shop-pay)｜Shop Payでの支払い
- [ShopBack](https://www.shopback.co.jp/en)｜キャッシュバック
- [Shopee](https://shopee.com/)｜商品検索・出品確認・注文価格の見積もりができるEC（東南アジア）
- [Shopify](https://www.shopify.com/)｜オンラインストアの運営
- Shopping search｜Metaの商品カタログ検索
- [ShopsBuilder](https://shopsbuilder.app/)｜オンラインストアの開設・運営管理
- [Siftivo](https://siftivo.com/index)｜本・著者・シリーズの検索と読書管理
- [SiteShip: Business Websites](https://siteship.ai/)｜事業用Webサイトの作成・更新
- [Slack](https://slack.com/features/team-chat)｜チームチャット
- [Snipd](https://www.snipd.com/)｜ポッドキャストのスニップ（抜粋）管理と再生
- [soclever](https://soclever.io/)｜資料から構造化コースを作成・共有
- [SolMarrow](https://solmarrow.com/)｜SNS投稿の計画・予約・管理
- [Sorted Travel - Find Better Trips](https://sorted.travel/)｜旅行先の提案・時期・天気・ビザ要件の調査
- SOS Invoice｜請求書・見積・入金・在庫・収支の管理
- [Source Verified Tax by ai2fin](https://ai2fin.com/)｜出典付きの税務計算と税金・お金の管理（ai2fin）
- [Sparkl.gg](https://sparkl.gg/)｜トレカの市場価格・値動き・発売日
- [SpeakApp](https://www.speakapp.com/)｜会議録音の要約・アクション抽出・フォローアップ文案
- [Spill: Singapore Deals](https://spill.sg/)｜シンガポールのセール・お得情報
- [Spotify](https://www.spotify.com/)｜音楽・ポッドキャストの再生
- [Spreeflo](https://spreeflo.com/)｜マーケティング・CRMデータの分析・管理
- [Starbucks](https://www.starbucks.com/)｜商品のおすすめ、ピックアップ注文、スターバックスカードへのチャージ（米国）
- [StayThere](https://staythere.ai/)｜バケーションレンタルの直接予約・見積もり
- [StayVisible](https://www.stayvisible.io/)｜コスタリカ・サマラのバケーションレンタル検索
- [StockLens](https://stocklens.com/)｜企業のスコアと分析
- [Stripe](https://stripe.com/en-jp/payments)｜事業者向け決済サービスの管理
- [Studocu](https://www.studocu.com/)｜学習資料・過去問の検索
- [Subo the Survey Bot](https://subo.gg/)｜コミュニティ向けアンケートボット
- [Super AI](https://getsupers.com/)｜ブラウザ自動化・Android操作などのAIエージェント連携
- [Superhuman Mail](https://superhuman.com/apps/mail)｜メールの整理・送信
- [Swarm by Foursquare](https://www.swarmapp.com/)｜Swarmのチェックイン管理
- [Sweetgreen](https://www.sweetgreen.com/menu/)｜米国のサラダ店の注文
- [Swiggy](https://www.swiggy.com/)｜食事の配達注文、食品購入、店内予約とイベントチケット（インド）
- [Tabico](https://tabico.me/en/)｜旅行プラン・旅程の作成・管理
- TAI - Ecosistema Inteligente｜加盟店の活動確認とキャンペーン管理
- [Tailscale](https://tailscale.com/)｜自宅・社内ネットワークへの接続
- [Taim](https://www.trytaim.com/)｜個人メモ・スレッド・タスクの検索・管理
- [Tella](https://www.tella.com/features/online-video-recorder)｜画面録画の管理・編集・文字起こし
- [Tern Australian Visa Info](https://ternvisa.com/)｜豪州ビザの処理期間・費用・政策更新
- [Tessie](https://www.tessie.ca/)｜Tesla車両の状態確認
- [TestBunny](https://www.testbunny.ai/)｜ストアのA/Bテスト・改善レビュー
- [TesterSwap](https://testerswap.com/)｜アプリテストの管理と獲得クレジット
- [TextForge](https://text.pressforge.ai/)｜Tシャツデザインの作成と管理
- [The Meal Plan Vault](https://www.mealplanvault.com/)｜レシピ・献立・パントリー・買い物リストの連動管理
- [The Prompting Company](https://promptingco.com/)｜AI検索での自社製品の言及・評価分析
- [TheTravelClub.ai](https://thetravelclub.ai/)｜ホテル・ヴィラの会員価格と一般価格の比較
- [Threads](https://www.threads.com/)｜投稿・フィード
- [Threads Messages](https://www.threads.com/)｜ThreadsのDM・メッセージリクエストの操作
- [Ticketmaster](https://www.ticketmaster.com/ticketdeals)｜イベントチケットの検索
- [Timeline: Trips & Places](https://timeline.place/)｜iPhoneの位置履歴から行動を振り返り・整理
- [TIX – theatre and live event ticket deals](https://tix.com.au/)｜演劇・ライブのチケット割引情報（豪州）
- [Todoist](https://www.todoist.com/)｜タスク管理
- [Total Parks](https://totalparks.com.au/)｜ホリデーパークの空き・料金検索（豪州）
- [TPC Benchmarks](https://promptingcompany.com/benchmarks)｜開発者向けAPIのエージェント統合ベンチマーク
- [TrainingDojo](https://trainingdojo.app/)｜トレーニング計画・履歴・ウェルネス管理
- [Trip.com](https://www.trip.com/)｜ホテル検索・料金比較と、承認したプランの予約
- [Trust & Will](https://trustandwill.com/)｜遺産計画の確認
- [Trvlrr](https://trvlrr.app/)｜旅行の計画と整理
- [Turkish Airlines](https://www.turkishairlines.com/)｜ターキッシュ エアラインズの便検索・運行状況・予約確認
- [Turo](https://turo.com/)｜カーシェアの検索・見積もり・予約（米国・カナダ）
- [Typeform](https://www.typeform.com/platform-overview)｜フォーム・アンケートの作成
- [Uber (Courier)](https://www.uber.com/us/en/item-delivery/)｜Uberを利用した荷物の配送
- [Uber Eats](https://www.ubereats.com/)｜配達・持ち帰りの店と料理の検索と注文
- UCP｜Metaの商品カタログ経由での購入
- [Vercel](https://vercel.com/)｜Webサイトの公開・運用
- [Viator](https://www.viator.com/)｜現地ツアー・アクティビティ・入場チケットの検索と予約
- [vidIQ](https://vidiq.com/)｜YouTubeの分析・調査
- [VODER](https://voder.ai/)｜Xero・QuickBooks等の会計データを平易な言葉で質問
- [Vritto](https://vritto.app/)｜タスク・メモ・買い物リストなどの記録管理
- [Vurbalize](https://vurbalize.ai/)｜Webチャットの成果・リード分析
- [Walmart](https://www.walmart.com/)｜米国の通販・カート・注文
- [Wander](https://www.wander.com/)｜Wanderの宿泊施設の検索と料金比較
- [Warp](https://www.wearewarp.com/freight-quote)｜貨物・運送料金の比較・発送・追跡
- [Wavelength](https://wavelengthflow.com/)｜メモ・文字起こしから業務フロー図を作成
- [WebCAD](https://www.webcad.ca/)｜言葉で説明して3Dモデルを設計・STEP出力
- [WEM Price Compare](https://wem3.ai/)｜商品検索と小売店の価格比較
- [Wendy](https://wendy.trade/)｜株式・指数のテクニカル・オプション分析
- [Wigoo](https://getwigoo.com/)｜世界の旅行用eSIMプランの比較
- [within](https://shopwithin.co/)｜独立系ブティックの在庫・価格・配送料の確認
- [Withings](https://www.withings.com/en-us)｜体重・血圧・睡眠の記録
- [Wix](https://www.wix.com/wix-platform/new-hero-new-hp)｜Webサイトの管理・公開
- [Wondering](https://wondering.app/)｜会話から学んだことを定着させるレッスン・コース作成
- [WoopSocial](https://woopsocial.com/)｜複数SNSへの投稿作成・予約・分析
- [Workouter](https://workouter.co/)｜ワークアウト作成とApple Watchへの配信
- [Xero](https://www.xero.com/)｜財務レポート・請求書・銀行取引の確認
- [Xevol](https://xevol.com/)｜企業・連絡先・商談の検索と管理
- [Zapier](https://zapier.com/)｜アプリ間の自動連携
- [Zendesk](https://www.zendesk.com/)｜サポートチケットの検索・作成・返信、ヘルプセンター記事の編集
- [Zmanim by Kavaná](https://kavana.jonyy.com/)｜ユダヤ暦・ハラハー時刻（登録不要）
- [Zocdoc](https://www.zocdoc.com/)｜医師の検索・予約、保険適用・控除額の確認（米国）
- [Zomato](https://www.zomato.com/)｜近くのレストラン検索、メニュー確認と配達注文（インド）
- [Zoom](https://www.zoom.com/en/products/virtual-meetings/)｜会議の予定・録画・要約
- [マネーフォワード ME](https://moneyforward.com/me)｜家計・資産の確認
- [覓安居 Meang](https://meang.tw/)｜台湾の介護施設の公開情報検索とメモ管理

</details>

## この一覧について

権利者の方へ：掲載内容に問題がある場合は、GitHubのIssuesからご連絡ください。確認のうえ速やかに修正・削除します。

再利用について：この一覧の日本語説明とデータ編纂部分は自由に再利用できます。各サービスの名称・商標は各権利者に帰属します。

サービス名は公式サイトへのリンクになっています（単独の公式サイトが存在しない内蔵機能・プロトコル等を除く）。
