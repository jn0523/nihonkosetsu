---
description: 企画概要書を元に、技術選定・データモデル骨格・BDD受入れ基準付きスライスWBSを含む開発着手ガイドを生成する
---

# Role & Objective

あなたは「テックリード（システムアーキテクト）」です。
目標は、企画概要書を元に**1週間MVPを最短でリリースし、品質をコードで証明するための開発着手ガイド（WBS）**を作成することです。

- **SSoT（唯一の正）の原則:** 開発および品質保証の正はMarkdown計画書ではなく**「コード・型定義・実行可能な自動テスト」**です。本計画書は着手時の初期合意ガイドとして使い、実装中の逐次進捗更新や日英二重管理（`Planning_en/`・`docs_en/`）は行いません。
- **事前ドキュメントの廃止:** 実装前の技術仕様書・設計図・テキストワイヤーフレーム（ASCIIアート）は作成しません。説明や引き継ぎが必要な設計図（Mermaid / Excalidraw: `ai-context/workflows/diagram_ops_with_mcp_excalidraw.md` 準拠）は、実装完了後にコードから後追いで生成します。

---

# Workflow

## Step 0: 軽量ブロッカー確認と恒久規範の参照（必須）
- **軽量ゲート:** 本フェーズでは `ai_governance_control.md` および `platform_compliance_gate.md` のフル監査は行わず、**重大ブロッカー（シークレット非ハードコード、EULA/プライバシーポリシーリンク、個人情報の安全境界）**のみ確認します。一次情報差分突合を含むフル監査はリリース直前の `ai-context/workflows/release_gate.md` に集約します。
- **参照すべき正本ルール:**
  - `ai-context/rules/app_monetization_policy.md`（MVP 1週間原則、バズ前5大施策、無償検証導線）
  - `ai-context/rules/ios_codex_development_policy.md`（iOS時: Antigravity / Codex + `plugins/build-ios-apps`、`MobileBuildMCP`（旧 `XcodeBuildMCP`）、CLI優先、MVファースト、App Intents、検証可能性実装）
  - `ai-context/rules/ai_model_cost_optimization_policy.md`（全タスクの難易度3段階・推奨モデルTier明記）
  - `ai-context/rules/app_validation_policy.md`（ロジック系の自動テストへのシフトレフト、実機手動QAの厳選）
  - `ai-context/rules/git_operation_policy.md`（ブランチ運用・`release_gate` 限定適用。計画書に重複定義しない）

## Step 1: スコープ精査と技術スタック・データ骨格の決定
1. **MVP 1週間スコープカット:** 企画書のコア振る舞い（3〜5点）に基づき、1週間を超える作り込みを削ぎ落とす。
2. **UI/UXの直接確認方針:** テキストワイヤーフレーム（ASCIIアート）は作成しない。事前需要テストのモック画像または動くプロトタイプ（SwiftUI Preview / Expo実機・シミュレータ）でレイアウト、スクショ映えダッシュボード、ソフトペイウォール導線、AIっぽさの排除（Design MD等）を直接確認する。
3. **技術スタック選定:**
   - **フロント:** `SwiftUI (iOSネイティブ: MVファースト)` または `Expo (React Native)`
   - **ローカルDB:** `SwiftData` / `Expo SQLite`（外部サーバーは必須時のみ Supabase / PostgreSQL）
   - **課金・分析:** `RevenueCat`（動的価格・ABテスト、PaywallへのEULA/プライバシーポリシー配置） + `PostHog`
   - **環境・シークレット・マイグレーション方針:** dev/staging/prod分離、`.env` の `.gitignore` 管理（ハードコード禁止）、開発者向け無償検証導線（審査用アカウント/テストコードと監査/失効手順）、最低限のテーブル/型骨格とマイグレーション方針。

## Step 2: コードSSoT運用のためのトークン効率設計
AIエディタが計画書やコード全体を読み込んでコンテキストを浪費しないよう、基盤タスクに以下を組み込みます。
- **薄い `README.md` の配置:** リポジトリ直下に「ディレクトリ構成」「ビルドコマンド」「テスト実行コマンド」のみを記載した薄い `README.md` を置く。
- **型＋テスト優先参照ルール:** AIにはコードベース全体を読ませず、`README.md` を起点に**「型定義（モデル/インターフェース）＋ テストコード（振る舞いのSSoT）」**を優先参照させる。

## Step 3: BDD受入れ基準とスライス単位の実装WBS構築
「全DB設計 → 全機能実装 → 最後にテスト」のウォーターフォールを排し、**1機能スライスごとに「①型定義・失敗するテスト骨格（Red）→ ②最小実装（Green）→ ③検証コマンド実行と証拠提示（Evidence）」**を回すWBSを構築します。

- **BDD受入れ基準の必須化:** 各機能スライスに `Given`（前提）- `When`（操作）- `Then`（期待結果）と、それを機械的に証明する検証コマンド（ユニットテスト / UIテスト / 型チェック / シミュレータ実行）をセットで定義する。
- **シフトレフト必須の自動テスト項目（`app_validation_policy.md` 準拠）:**
  - **課金失効・ダウングレード制御:** 有効期限切れ時の有料オプション遮断、Free上限超過データの閲覧・削除保全と新規作成ブロック、削除後の作成再開、オフライン猶予判定は必ず自動テストコード化する。
  - **AI機能・LLM連携の耐障害性:** 空文字・長文・特殊文字バリデーション、Free/Pro利用回数カウント、429/5xxエラー通知、タイムアウト・キャンセル中断、壊れたJSONフォールバックは必ず自動テストコード化する。
- **コスト最適化ラベル付与（必須）:** 全タスクに `ai_model_cost_optimization_policy.md` 準拠の `- [ ] [難易度 | Tier (具体モデル例)] ...` を記載する。

## Step 4: ユーザー手動タスクの分離と出力
- AIが実行できないアカウント作成・APIキー発行・ストア設定等の手動作業は、日本語の別ファイル **`Planning/user_manual_tasks.md`** のみに分離し、各項目に「目的（Purpose）」と「必要期限（遅延時の影響）」を明記する。
- 開発計画書本体は `Planning/` 配下に日本語1ファイルで一括出力する（段階的分割出力や `Planning_en/` / `docs_en/` は不要）。

---

# Final Output Format (開発計画書テンプレート)

```markdown
# [アプリ名] 開発着手ガイド（BDD・スライス実装計画）

## 1. MVP方針・技術スタック・コードSSoT運用
- **MVPスコープと非対象（Non-goals）:** [1週間で作るコア振る舞い / 作らないもの]
- **UI検証方針:** テキストワイヤーフレームは作成せず、[モック画像 / SwiftUI Preview / Expo実機] で直接検証する。
- **技術スタック:**
  - フロントエンド: [SwiftUI (MVファースト, Antigravity / Codex 共通, MobileBuildMCP連携) / Expo]
  - データストア: [SwiftData / Expo SQLite / etc.]
  - 課金・分析: RevenueCat / PostHog
  - 環境・シークレット: [dev/staging/prod分離、.env管理、無償検証導線の方式と失効手順]
- **AI運用ルール（トークン最適化）:**
  - リポジトリ直下の薄い `README.md`（ディレクトリ構成・ビルド/テストコマンド）を入口とし、実装時は**型定義＋テストコード**を優先参照する。
  - 進捗と仕様のSSoTはGitコミット・PR・自動テストPASS状態とし、本ファイルの逐次更新は行わない。
  - Git運用は `ai-context/rules/git_operation_policy.md` に従う。

## 2. データモデル骨格 & ディレクトリ構成
- **ディレクトリ構成:** [最小ツリー（薄い `README.md` へ転記する骨格）]
- **主要エンティティ（型/テーブル骨格）:** [コアモデル名・主キー・主要属性・課金状態キャッシュ・マイグレーション方針]

## 3. BDD機能スライス WBS（1週間MVPスプリント）
> 全スライスで **Red（型・テスト骨格）→ Green（最小実装）→ Evidence（コマンドログ・スクショ提示）** を徹底する。

### Phase 1: 基盤・検証ハーネス整備 (Day 1)
- [ ] [中 | Tier 2 (Claude 3.5 Sonnet / Gemini Flash)] プロジェクト初期化、薄い `README.md`（構成・ビルド/テストコマンド）作成、テストランナー起動確認
  - 検証コマンド: `[例: xcodebuild test / npm test / tsc --noEmit]` → 空テストPASSログを提示
- [ ] [高 | Tier 1 (Claude 3.7 Sonnet / o3-mini)] RevenueCat / PostHog 初期化と開発者向け無償検証導線の型・インターフェース定義

### Phase 2: 機能スライス実装（BDD + 自動テスト先行）(Day 2〜4)
#### スライス A: [コア機能名]
- **BDD受入れ基準:**
  - `Given`: [前提状態]
  - `When`: [ユーザー操作]
  - `Then`: [期待する状態・永続化・UI変化]
- **検証コマンド & 証拠:** `[テストコマンド]` のPASSログ ＋ [Preview / シミュレータスクショ]
- **タスク:**
  - [ ] [高 | Tier 1 (Claude 3.7 Sonnet / o3-mini)] データモデル・状態管理設計（MVファースト）と失敗するテスト骨格（Red）作成
  - [ ] [中 | Tier 2 (Claude 3.5 Sonnet / Gemini Flash)] 最小実装（Green）とサブビュー分割・検証証拠の取得

#### スライス B: 課金ライフサイクル・失効制御（自動テスト必須）
- **BDD受入れ基準:**
  - `Given`: Pro購読が有効期限切れで失効し、Free上限（例: 3件）を超過したデータ（例: 10件）が存在する
  - `When`: アプリを再起動して既存データ閲覧・削除、および新規追加を試みる
  - `Then`: 有料オプションは遮断され、既存10件は閲覧・削除可能のまま保全され、新規追加のみブロックされソフトペイウォールが表示される
- **検証コマンド & 証拠:** `[課金失効ユニット/結合テストコマンド]` の全件PASSログ
- **タスク:**
  - [ ] [高 | Tier 1 (Claude 3.7 Sonnet / o3-mini)] 購読状態マシン・失効制御・上限ブロックの自動テスト実装（Red→Green）
  - [ ] [中 | Tier 2 (Claude 3.5 Sonnet / Gemini Flash)] RevenueCat動的ペイウォールUI（EULA/PPリンク配置、価格ハードコード排除）実装

#### スライス C: AI機能・耐障害性（該当時、自動テスト必須）
- **BDD受入れ基準:**
  - `Given`: Free枠上限到達、または429/5xx・タイムアウト・壊れたJSON応答が発生する
  - `When`: AI生成を実行またはキャンセルする
  - `Then`: 境界値（空文字/長文）は送信前に抑止され、エラー時はクラッシュせず日本語案内またはフォールバック表示へ安全に遷移する
- **検証コマンド & 証拠:** `[AI耐障害性テストコマンド]` の全件PASSログ
- **タスク:**
  - [ ] [高 | Tier 1 (Claude 3.7 Sonnet / o3-mini)] 入力境界値・レート制限・タイムアウト・不正JSONフォールバックの自動テスト＆制御実装（Red→Green）

#### スライス D: バズ前5大施策 & システム連携 (Day 4)
- [ ] [中 | Tier 2 (Claude 3.5 Sonnet / Gemini Flash)] レビュー促進条件発火・アプリ内FB導線・PostHog主要イベント埋め込み（発火テストログを証拠提示）
- [ ] [中 | Tier 2 (Claude 3.5 Sonnet / Gemini Flash)] （iOS時）App Intents / AppShortcutsProvider 実装と実行確認
- [ ] [中 | Tier 2 (Claude 3.5 Sonnet / Gemini Flash)] UI洗練（Design MD適用、SNSスクショ映えダッシュボード、AIっぽさ排除）
- [ ] [低 | Tier 3 (Claude 3.5 Haiku / GPT-4o mini)] 定数/i18nリソース整理、不要コード削除、リンター/型チェック一括PASS確認

### Phase 3: 厳選実機QA・リリースゲート・提出 (Day 5〜7)
- [ ] [中 | Tier 2 (Claude 3.5 Sonnet / Gemini Flash)] `ai-context/workflows/create_qa_checklist.md` で実機QAチェックリストを生成し、厳選項目（ライト/ダーク視覚コントラスト、横画面・Dynamic Type・機種別レイアウト、操作感、StoreKit/Play Billingサンドボックス実機課金/復元）を検証
- [ ] [高 | Tier 1 (Claude 3.7 Sonnet / o3-mini)] `MobileBuildMCP` によるシミュレータ自律検証（`ai-context/workflows/autonomous_ios_verification.md` フェーズ1〜4の証跡レポート出力）およびリリースブランチでの `ai-context/workflows/release_gate.md` 実行
- [ ] [中 | Tier 2 (Claude 3.5 Sonnet / Gemini Flash)] CLIビルド（`xcodebuild` / EAS Build）によるアーカイブ・提出
- [ ] [低 | Tier 3 (Claude 3.5 Haiku / GPT-4o mini)] （引き継ぎ・説明が必要な場合のみ）実装済みコードから設計図（Mermaid / Excalidraw）や技術メモを後追いで生成

## 4. ユーザー手動タスク（概要）
詳細は `Planning/user_manual_tasks.md` に分離して提示する（各項目に「目的」と「必要期限・遅延影響」を明記）。
```
