# ミセノバ 概要（2026年12月18日の見本）

飲食店のための、AIバックオフィス（スマホ・タブレット・PCのWebアプリ）。
このファイルは、ほかのAIに読ませるための文字だけの概要です。数字・名前はすべて見本です。

## どんなアプリか
- 撮るだけ・押すだけで、売上・経費・資金・書類・シフトの事務が1つにまとまる。
- 画面は「丸」を押していく形。経営者の画面は「経営」と「実務」の2つの丸＋まん中のAI。
- 役わり：経営者・管理社員・経理・事務・社員・スタッフ。役わりごとに使える丸を決める（役わりの中身）。
- 数字は手で書かず、日報・伝票・打刻などの元の数字から毎回計算する。どの画面でも同じ答えになる。
- 売上・経費の目標と実績は税抜きでくらべる。資金繰りは税込み。
- AIは数字を見て、知らせと作戦（案）を出すだけ。決めるのはお店。AIに見せる範囲はお店が決める。住所・電話・マイナンバーはAIに渡さない。
- 書類（雇用契約書・見積書・請求書・納品書・領収書・給与明細など）は、AIと相談してひな形を作り、書式原本から発行し、発行した物は保管する。
- レジはスマレジとSquareにつなげる（CSVの取り込みはしない）。
- 日本語と英語、白と暗いの見た目を選べる。

## 料金
- 1店舗 月2,980円（税別・経営者1人込み）。
- 管理社員・経理・事務は1人 月300円（日割り）。社員とスタッフは何人でも無料。
- はじめの1か月は無料（モニター店は3か月）。支払いはカードだけ。紹介すると、紹介した店も相手も1か月無料。

## 画面の一覧（61画面＋自動でやること）

### まん中のAI（やることの知らせ・分析と作戦・機能を探す）
- 今やること：今やることを、急ぎ→期限の近い順に。終わったものは消える（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v000_w.jpg ）
- AI分析：今月の売上の見込み・先月とのくらべ・アプリの数字から出した作戦（やる／やらないを残す）（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v001_w.jpg ）
- 探す：言い方が少しちがっても見つかる。見つからないときはAIに聞ける（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v002_w.jpg ）

### 経営（目標・損益・資金・会社（経営者の丸））
- 目標：売上・食材費・飲料費・人件費・その他の目標（税抜き）と定休日（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v024_w.jpg ）
- 月の損益：税抜きの売上から利益まで。店ごと・全店（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v012_w.jpg ）
- 損益分岐点：利益が出る売上の線と、今月の余裕（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v013_w.jpg ）
- 資金繰り表：残高の見込み。目安を下回ると赤で知らせる（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v014_w.jpg ）
- 入出金の予定：入ってくる・出ていくお金の予定（自動で入る物と手で入れる物）（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v015_w.jpg ）
- 借入：借入ごとの残り・利率・毎月の返済。利息は固定費に、返済は資金繰りに自動（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v016_w.jpg ）
- シミュレーション：売上や経費を動かすと、利益と残高がどう変わるか（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v017_w.jpg ）
- 会社の情報：会社名・住所・インボイス番号・口座（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v018_w.jpg ）
- 店舗を追加：店を足す（料金は店舗の数×2,980円で自動）（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v019_w.jpg ）
- 給料日：店ごとの締め日と払う日。次の給料の日がすぐ出る（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v020_w.jpg ）
- 売上の設定：消費税の率・昼夜の分け方・決済の手数料の率（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v021_w.jpg ）
- 料金とカード：今の料金・カード・請求の記録・紹介のお礼（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v022_w.jpg ）
- 解約する：解約の前の確かめ（使えなくなる日・データを消す日）（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v023_w.jpg ）

### 実務 › 店舗（売上・経費・棚卸し・衛生管理・マニュアル・撮る）
- 売上：日・週・月：日・週・月の売上と目標とのくらべ（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v003_w.jpg ）
- メニュー別：メニューごとの売上と皿数・杯数（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v004_w.jpg ）
- 現金の過不足：お札・小銭の枚数を入れるだけで過不足が出る（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v005_w.jpg ）
- 支出の一覧：その月の支出の一覧。しぼりこみ・探す・直す（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v006_w.jpg ）
- 固定費：家賃・リースなど毎月の固定費。毎月その日に自動で入る（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v007_w.jpg ）
- 棚卸し：月末に数えるだけ。在庫金額と原価率が出る（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v008_w.jpg ）
- 衛生管理：温度・チェックの記録と確認。保健所に見せる表（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v009_w.jpg ）
- マニュアル：お店の手順を写真・動画で（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v010_w.jpg ）
- 撮る：日報・伝票・書類を撮ると、AIが読んで分ける（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v011_w.jpg ）

### 実務 › バックオフィス（支払い・保管・期限・書類・会計出力）
- 業者支払い：掛けの支払い。期限切れは赤で先頭に（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v025_w.jpg ）
- 給与支払い：給料の振り込み。振り込んだ日を残す（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v026_w.jpg ）
- 支払い：給与明細：給与明細を確かめて送る（自動／手動）（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v027_w.jpg ）
- 重要書類：契約書・許可証などの原本を保管。期限が来たら知らせる（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v028_w.jpg ）
- 届いた書類：アプリ・メール・LINEに届いた書類を1つにまとめる（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v029_w.jpg ）
- 給与明細：送った給与明細を5年保管。人・月で探せる（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v030_w.jpg ）
- 期限・更新：許可・資格・契約・点検・保険の期限を近い順に（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v031_w.jpg ）
- 人あての書類：ひな形を作る：人あての書類のひな形をAIと作る（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v032_w.jpg ）
- 人あての書類：書式原本：確定した人あてのひな形（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v033_w.jpg ）
- 人あての書類：発行する：雇用契約書などを発行して本人に送る（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v034_w.jpg ）
- 人あての書類：発行した書類：発行した人あての書類と、返ってきたか（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v035_w.jpg ）
- 取引先あての書類：ひな形を作る：見積書・請求書などのひな形をAIと作る（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v036_w.jpg ）
- 取引先あての書類：書式原本：確定した取引先あてのひな形（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v037_w.jpg ）
- 取引先あての書類：発行する：見積書・請求書などを発行して送る（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v038_w.jpg ）
- 取引先あての書類：発行した書類：発行した取引先あての書類と入金の予定（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v039_w.jpg ）
- 会計出力：会計ソフト（マネーフォワード・freee）に入れる形で出す（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v040_w.jpg ）

### 実務 › スタッフ（シフト・申請・勤務と有給・連絡・メンバー）
- シフト表：見る：月のシフト。要る人数より少ない日はオレンジ（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v041_w.jpg ）
- シフト表：作る：日ごとにシフトを決めて確定・全員に知らせる（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v042_w.jpg ）
- 申請・交代：シフトの交代と打刻の修正を承認する（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v043_w.jpg ）
- 勤務実績：今日の出勤の様子と打刻の修正（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v044_w.jpg ）
- 有給休暇：有給の残り・期限と、年5日の注意（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v045_w.jpg ）
- お店からの連絡：お店からスタッフへの連絡と、読んだ人の数（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v046_w.jpg ）
- スタッフ報告：スタッフからの報告（急ぎは赤）への返事（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v047_w.jpg ）
- スタッフ一覧：スタッフの登録内容・役わり・退社（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v048_w.jpg ）
- 招待する：LINEで招待のリンクを送る（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v049_w.jpg ）
- 役わりの中身：役わりごとに、使える丸を決める（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v050_w.jpg ）

### 実務 › 設定（お店の決まり・レジ・AIとデータ・紹介・言葉）
- 店舗の情報：店ごとの店名・住所・業態・席数・営業時間・レジ（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v051_w.jpg ）
- 打刻の設定：打刻の場所・時刻の数え方・休憩の決まり（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v052_w.jpg ）
- 労働時間：週の上限・変形労働時間制・割増の率（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v053_w.jpg ）
- スマレジ：スマレジとつないで、売上を自動で取り込む（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v054_w.jpg ）
- Square：Squareとつないで、売上を自動で取り込む（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v055_w.jpg ）
- 自動でやること：AIが決まった時刻や伝票が届いたときに事務を進める8つのしごと（売上の取り込み・急な変化・毎朝の分析・伝票の読み取り・支払い期限・打刻漏れ・シフト不足・会計ソフトへの送信）をオン・オフ。今日の記録で「結果・きっかけ・使ったデータ・判断の理由」が見られる。AIが決めない物（読めない税率・打刻の時刻・お金が動くこと・外に送ること）は「今やること」の「AIの確かめ待ち」に出て、人が押すまで進まない（画面写真はまだ）
- AIに見せる範囲：AIに見せてよい物を7つから選ぶ（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v056_w.jpg ）
- データ出力：データをまとめて書き出す（確かめてから）（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v057_w.jpg ）
- AI初期設定：メニュー表・シフト表・名刺を撮ると、AIが読んで設定する（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v058_w.jpg ）
- 紹介する：紹介するとお店も相手も1か月無料（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v059_w.jpg ）
- 言葉：日本語と英語（自分の画面だけ）（画面写真：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/shots/v060_w.jpg ）

## 動く見本（さわれるWebページのコード）
- スマホ：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/app/phone.html
- タブレット：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/app/tablet.html
- PC：https://raw.githubusercontent.com/ten1021/misenoba-insta/main/overview/app/pc.html
