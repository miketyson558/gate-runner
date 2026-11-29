# Creator Earnings, RPM & Brand Deal Rate Simulator (2026) v23.4

## 1. 概要
**Creator Earnings, RPM & Brand Deal Rate Simulator (2026) v23.4** は、クリエイターが月間再生数・投稿本数・ジャンル・視聴者層・企業案件の有無・制作可能時間をもとに、4つの主要プラットフォームの収益比較・クロスポスト合算・90日収益予測・案件見積作成までをブラウザ単体で完結できるWebアプリケーションです。

### 対応プラットフォーム
1. **YouTube Long-Form（通常動画）**
2. **Instagram Reels（リール）**
3. **TikTok Creator Rewards（1分以上の対象動画）**
4. **YouTube Shorts（ショート動画）**

---

## 2. 同梱ファイル構成
本パッケージ（`creator-earnings-simulator-v23_4-package.zip`）には以下のファイルが含まれています。
* `creator-earnings-simulator-v23_4.html` — アプリケーション本体（HTML / Tailwind CSS / JavaScript 一体型ソースコード・完全版）
* `README.md` — 本説明書（Markdown形式・機能仕様・使い方・計算ロジック解説）

---

## 3. クイックスタート（起動・公開方法）
1. **ローカルで起動する場合**: `creator-earnings-simulator-v23_4.html` をダブルクリックし、Chrome / Safari / Edge などのブラウザで開くだけで即座に動作します（サーバー構築やビルド不要）。
2. **Web公開する場合**: GitHub Pages、Netlify、Vercel、Cloudflare Pages などに `creator-earnings-simulator-v23_4.html`（必要に応じて `index.html` にリネーム）をアップロードするだけで公開できます。

---

## 4. 主な機能と使い方

### A. 基本シミュレーション設定（左カラム）
* **入力モード切替 (`Total Views` / `Uploads × Avg`)**
  * **Total Views（総再生）**: 月間合計再生数（10,000〜10,000,000）を対数スライダーまたはプリセット（10K / 100K / 250K / 1M / 5M）で指定します。
  * **Uploads × Avg（本数分解）**: 月間投稿本数（1〜60本）と1本あたりの平均再生数を掛け合わせて月間リーチを算出します。
* **ペルソナプリセット (`🤖 AI` / `💰 Fin` / `⚡ Short`)**
  * 代表的なクリエイター構成をワンクリックで読み込みます。
* **ジャンル選択 (`Content Niche`)**
  * Finance & Business / Tech, AI & Software / Education & How-To / Lifestyle, Beauty & Fitness / Entertainment & Gaming の5ジャンルから2026年基準のRPM・スポンサーCPMを自動適用します。
* **視聴者層 (`US / Tier1` / `Global`) & TikTok動画尺 (`1m+` / `<1m`)**
  * 視聴者地域による単価係数（Globalは0.42倍）およびTikTok Creator Rewardsの1分以上条件（対象再生割合約52%）を切り替えます。
* **Brand Deals（企業案件） & Custom RPM（実測単価手動調整）**
  * 企業案件収益のON/OFF、および実測のYouTube Long RPM・TikTok RPM・Sponsor CPMの上書き設定が可能です。
* **目標達成ライン (`Views needed for $X/mo`)**
  * 右カラムの `Living Goal` と連動し、目標月収を達成するために各プラットフォームで必要な月間再生数をリアルタイム表示します。

### B. 収益比較・マルチ展開合算・共有機能（右カラム＆上部バー）
* **At-a-Glance Earnings Gap**: 4媒体の広告収益（Ad Payout）と企業案件収益（Brand Deals）を積み上げ棒グラフで一括比較します。
* **1-Video Cross-Platform Stack & Freedom Runway**: 1本の動画を複数プラットフォームへ同時展開（クロスポスト）した場合の合算月収と、目標生活費（`Living Goal`）に対する達成率（独立ライン）を可視化します。
* **💼 Rate Card（案件見積＆英語交渉メール生成）**: 1本あたりの平均再生数に応じた「60秒ミドルロール」「専属動画」「3本セット」の見積額と、コピーしてそのまま使える英語の返信テンプレートを生成します。
* **📤 Share Menu & 🖼️ Share Card**: シナリオURLの共有、テキストサマリーのコピー、X / Reddit 投稿、1080×1080 PNGレポート画像の書き出しに対応しています。
* **💾 Save & CSVエクスポート**: 試算パターンを最大10件保存し、BOM付きUTF-8のCSVファイルとしてダウンロードできます。
* **EN + 日本語 切替**: 画面右上のボタンから英語UIと日英バイリンガルガイド表示をいつでも切り替えられます。

### C. 成長・戦略・健全性診断ラボ（下部セクション）
1. **Creator Growth Planner**: 今日のおすすめ投稿プラン、7日間投稿カレンダー、目標収益までの必要再生数・投稿数、バイラルスコア、コンテンツアイデアを自動生成します。
2. **Creator Health Check**: 再生数と投稿本数の整合性、選択プラットフォーム、制作負荷などの矛盾・リスクを自動検査し、ワンクリック修正（`Auto-fix average views`）を提供します。
3. **90-Day Forecast Lab**: 月次成長率（0〜30%）を設定し、30日・60日・90日後の収益予測と目標到達までの月数を試算します。
4. **Creator Impact Lab**: 「再生数+50%」「投稿数+25%」「広告RPM+25%」「案件単価+20%（または新規案件導入）」の4つの改善レバーを比較し、最もインパクトが大きい施策を判定します。
5. **Creator Moat & Risk Radar**: 1媒体依存度・案件依存度・制作負荷・目標ギャップから収益構造の弱点をスコア化します。
6. **Creator Strategy Lab**: 週あたりの制作可能時間（5〜60時間）と戦略モード（Balanced / Revenue / Growth）から、時間単価（`$/h`）と推奨投稿配分を逆算します。
7. **Creator Reality Check**: 控えめ（-50%）・ベース・上振れ（2倍）の3ケースで30日間の現実的な収益レンジをストレステストします。

---

## 5. 計算ロジック概要
* **YouTube Long-Form**: `(月間再生数 / 1,000) × YT Long RPM + (案件ON時: (月間再生数 / 1,000) × Sponsor CPM × 0.65)`
* **Instagram Reels**: `広告収益 $0 + (案件ON時: (月間再生数 / 1,000) × Sponsor CPM × 0.28)`
* **TikTok Rewards**: `1分以上ON時: (月間再生数 / 1,000) × 0.52 × TikTok RPM + (案件ON時: (月間再生数 / 1,000) × Sponsor CPM × 0.20)`
* **YouTube Shorts**: `(月間再生数 / 1,000) × YT Shorts RPM + (案件ON時: (月間再生数 / 1,000) × Sponsor CPM × 0.11)`
* **Net Take-Home（手取り概算）**: 総収益の `72%`（税金・経費引当後の目安）

---

## 6. プライバシー・データ保存仕様
* すべての計算・画像生成・CSV書き出しはブラウザ内のクライアントサイドで完結し、外部サーバーへのデータ送信は一切行いません。
* 設定状態および保存済みシナリオはブラウザの `localStorage`（`creator_sim_state_v23` / `creator_sim_saved_v23`）に保存されます。
