---
description: iOS（SwiftUI）アプリを MobileBuildMCP でシミュレータ上にビルド・起動し、AI自身が全主要画面の巡回、状態別・負荷検証、コード修正、証跡レポート作成までを自律的に回す。create_qa_checklist の観点のうちシミュレータで検証できるものをAIが消化し、実機でしか確認できない項目だけを人間に引き継ぐ。
---

# ワークフロー: /autonomous-ios-verification

## 目的
実機検証のボトルネック（UIの使い心地、UX改善、データ処理・パフォーマンス）を減らすため、`ai-context/workflows/create_qa_checklist.md` の観点のうち**シミュレータで再現できるもの**を、人間ではなくAIが実行・修正・証跡化する。人間には**実機でしか判定できない項目だけ**を引き継ぐ。

## 適用タイミング
- 主要機能の実装完了時、TestFlight配布前、`release/*` 作成前（`release_gate.md` Step 3 の iOS 必須ゲート）。
- 日常の `feature/*` 開発では、変更した画面に絞って任意で実行してよい（全フェーズの実行は強制しない）。

## 参照する正本
| 種別 | ファイル | 用途 |
| :--- | :--- | :--- |
| Rule | `ai-context/rules/ios_codex_development_policy.md` | Accessibility ID・起動引数・OSLog・Evidence の実装義務 |
| Rule | `ai-context/rules/app_validation_policy.md` | 表示・課金失効・AI耐障害性の合格要件 |
| Skill | `ai-context/skills/ios-ux-perf-review-criteria.md` | 採点基準・閾値・スコアカード形式 |
| Workflow | `ai-context/workflows/create_qa_checklist.md` | 検証観点の全体像と、人間用チェックリスト |

## 安全規律
- 本番APIキー・実ユーザーアカウント・実課金を使わない。課金は StoreKit Configuration、通信は `-UITest_NetworkError` かモックで検証する。
- 書き込むのは対象リポジトリ内（ソース・`docs/qa/`）と DerivedData だけにする。`erase_sims` などシミュレータの初期化は、実行前にユーザーへ確認する。
- 同じ指摘について修正→再撮影のループは**最大3回**まで。収束しない場合は止めて、原因と選択肢を報告する（黙って修正し続けない）。

---

## Step 0: 事前準備（初回のみ）

### 0-1. MobileBuildMCP の接続確認
- MCPクライアント（Antigravity / Codex）のグローバル設定に MobileBuildMCP が登録され、`mobilebuildmcp --help` か MCP ツール一覧で接続を確認できること。
- 対象リポジトリ直下に `.mobilebuildmcp/config.yaml` が無い場合、AI自身が以下を自動検出して下記ひな形へ埋め込み、ファイルを生成する（`mobilebuildmcp setup` で対話的に作ってもよい）：
  1. `discover_projs` でプロジェクトを特定する（`.xcworkspace` があれば `workspacePath`、無ければ `.xcodeproj` を `projectPath` に指定）。
  2. `list_schemes` でアプリ本体のスキームを特定し、`scheme` に設定する。
  3. `list_sims` で利用可能な最新OSの iPhone を特定し、`simulatorName` に設定する。
- 既存の `.mobilebuildmcp/config.yaml` がある場合も、`enabledWorkflows` に `simulator` / `ui-automation` / `debugging` / `simulator-management` がすべて含まれているか確認し、不足があれば補完する。
- 生成・変更直後に `ui-automation` / `debugging` ツールがまだ MCP ツール一覧へ反映されていない場合は、`mobilebuildmcp <workflow> <tool>` の CLI フォールバックを使うか、セッション／エディタの再読込をユーザーへ案内する。

#### `.mobilebuildmcp/config.yaml` ひな形（各iOSリポジトリ直下へコピー）

```yaml
# MobileBuildMCP プロジェクト設定（SkillsBase 標準ひな形）
# 正本: SkillsBase/ai-context/workflows/autonomous_ios_verification.md
# 優先順位: session_set_defaults（実行時） > 本ファイル > 環境変数
schemaVersion: 1

# 既定は simulator のみ。UI操作（ui-automation）と LLDB（debugging）は明示的に有効化しないと使えない。
# simulator-management はダークモード切替（set_sim_appearance）等の環境設定に使う。
enabledWorkflows:
  - simulator
  - ui-automation
  - debugging
  - simulator-management

# エージェントが毎回プロジェクトやスキームを推測しないよう固定する（プロジェクトごとに書き換える）
sessionDefaults:
  projectPath: "./MyApp.xcodeproj"     # .xcworkspace の場合は workspacePath を使う
  # workspacePath: "./MyApp.xcworkspace"
  scheme: "MyApp"
  simulatorName: "iPhone 17"

# 社外送信を最小化したい場合は true（MobileBuildMCP 自身の内部エラー送信のみを止める）
sentryDisabled: true
```

> [!NOTE]
> ツールを有効にするほどエージェントのコンテキストを消費する。上記4つ以外（`device`, `xcode-ide` 等）は必要になった時だけ追加する。CLI（`mobilebuildmcp <workflow> <tool>`）は `enabledWorkflows` に関係なく全コマンドが使える。

### 0-2. アプリ側の仕込みを確認（不足があれば先に実装）
- [ ] すべてのインタラクティブ要素に `.accessibilityIdentifier("画面名_要素名")` が付いている。
- [ ] 起動引数4種（`-UITest_MockHeavyData` / `-UITest_EmptyState` / `-UITest_NetworkError` / `-UITest_ProExpired`）が `#if DEBUG` 内で効く。
- [ ] 読み込み・保存・検索・主要画面の初回描画で `[Perf]` ログが出る。
- [ ] UIテストターゲットと `XCTMetric` を使ったパフォーマンステストがある（無ければ Step 3-4 で作るか、N/A として理由を記録する）。

参考実装（最小構成。プロジェクトの構造に合わせて調整する）:

```swift
import Foundation
import os

/// 検証用起動引数を1か所に集約する。
/// Why: View に ProcessInfo の参照を散らばらせず、本番ビルドで確実に無効化するため。
struct LaunchEnvironment: Sendable {
    let mockHeavyData: Bool
    let emptyState: Bool
    let networkError: Bool
    let proExpired: Bool

    static let current: LaunchEnvironment = {
        #if DEBUG
        let args = ProcessInfo.processInfo.arguments
        // Why: "-key value" 形式の UserDefaults 解釈に依存せず、複数フラグを同時に指定できるよう contains で判定する
        return LaunchEnvironment(
            mockHeavyData: args.contains("-UITest_MockHeavyData"),
            emptyState: args.contains("-UITest_EmptyState"),
            networkError: args.contains("-UITest_NetworkError"),
            proExpired: args.contains("-UITest_ProExpired")
        )
        #else
        // Why: 本番ビルドではモック状態が混入しないよう常に無効にする
        return LaunchEnvironment(mockHeavyData: false, emptyState: false, networkError: false, proExpired: false)
        #endif
    }()
}

enum PerfLog {
    static let logger = Logger(subsystem: Bundle.main.bundleIdentifier ?? "app", category: "Perf")

    /// 処理時間を ms で記録する。
    /// Why: シミュレータの log から機械的に抽出して閾値判定・修正前後比較をするため、key=value 形式に統一する。
    /// Why(.notice): .info / .debug は既定では保存されず、後から log show で取り出せないため。
    static func measure<T>(_ event: String, screen: String, count: Int? = nil,
                           _ work: () async throws -> T) async rethrows -> T {
        let start = ContinuousClock.now
        defer {
            let elapsed = (ContinuousClock.now - start).components
            let ms = Int(elapsed.seconds * 1_000 + elapsed.attoseconds / 1_000_000_000_000_000)
            logger.notice("[Perf] event=\(event, privacy: .public) screen=\(screen, privacy: .public) count=\(count ?? -1, privacy: .public) duration_ms=\(ms, privacy: .public)")
        }
        return try await work()
    }
}
```

---

## フェーズ1: ビルド＆起動
1. `discover_projs` → `list_schemes` でプロジェクトとスキームを確定し、`list_sims` で対象シミュレータ（標準: 最新OSの iPhone。iPad対応アプリは iPad も）を選ぶ。`sessionDefaults` と違う場合は `session_set_defaults` で固定する。
2. `build_run_sim` でビルド・インストール・起動する（`launchArgs` は空）。ビルドエラーは最小の修正で直し、再ビルドする。
3. `screenshot` と `snapshot_ui` で初期画面を記録する。Accessibility ID が付いていない操作要素はこの時点で一覧化し、先に付与する。
4. 記録: スキーム名、シミュレータ名/OS、ビルド構成、コミットSHA。

## フェーズ2: UI/UX 自律巡回
1. 画面マップ（タブ、NavigationStack の遷移先、シート、設定画面）を作り、巡回順を決める。
2. 各画面で `snapshot_ui` → 要素参照で `tap` / `type_text` / `swipe` → 遷移後に `wait_for_ui` で待ち、`screenshot` を撮る。座標推測での操作は禁止。
3. 保存先: `docs/qa/autonomous/<YYYYMMDD>/before/<画面名>.png`。
4. `ios-ux-perf-review-criteria.md` の §1（UI/HIG・AIっぽさ）と §2（ペルソナUX）で採点し、スコアカードを作る。
5. Critical / Major から順に**コード修正 → 再ビルド → 同じ手順で再撮影**（`after/` へ保存）する。1つの指摘につき最大3回まで繰り返す。
6. 修正のたびに、変更した画面に絞った最小の検証を行う（全画面の再巡回は最後に1回だけ）。

## フェーズ3: 状態別・負荷検証
### 3-1. 起動引数による状態切替
`launch_app_sim`（再ビルドが必要なら `build_run_sim`）の `launchArgs` に指定して再起動し、関係する画面を巡回・撮影する。

| 起動引数 | 主な確認内容（スキルID） |
| :--- | :--- |
| `-UITest_MockHeavyData` | スクロール、検索・読込時間、ローディング表示（UX-6, PF-*, §3-3） |
| `-UITest_EmptyState` | 空状態UI、初回導線（UX-3, UX-7） |
| `-UITest_NetworkError` | エラー文言、再試行、入力保持、クラッシュしないこと（UX-8） |
| `-UITest_ProExpired` | 有料機能の遮断、超過データの保全、新規作成ブロック、ソフトペイウォール（UX-9） |

### 3-2. 環境設定の切替
- ダークモード: `set_sim_appearance`（使えない場合は `xcrun simctl ui <UDID> appearance dark`）。ライト/ダーク両方で撮影する。
- 文字サイズ最大: `xcrun simctl ui <UDID> content_size accessibility-extra-extra-extra-large`。終わったら `large` に戻す。
- 横画面: シミュレータの CLI からは回転できないため、UIテスト内で `XCUIDevice.shared.orientation = .landscapeLeft` にして撮影する（`XCTAttachment`）。できない場合は人間確認項目へ回す。
- 推奨の組み合わせ: `Dark × 文字最大 × MockHeavyData` を最悪条件として必ず1回は実行する。

### 3-3. OSLog 解析
- `build_run_sim` / `launch_app_sim` のログファイル、または `xcrun simctl spawn <UDID> log show --last 10m --style compact --predicate 'category == "Perf"'` で `[Perf]` 行を集める。
- 同じ条件で3回計測した中央値を、スキル §3-3 の閾値と修正前の値と比べる。

### 3-4. XCTMetric 計測
- `test_sim` でパフォーマンステストを実行する（`-only-testing` 等で対象を絞る）。テストが無い場合は、主要フロー1本（起動・一覧スクロール・検索）の `measure(metrics:)` テストを追加してから実行する。
- スキル §3-4 の基準で判定する。初回はベースラインとして記録する。

### 3-5. ボトルネックの解消
- 閾値超過・回帰・メインスレッドのブロック（`debug_attach_sim` → `debug_stack`）が見つかったら、スキル §3-1 / §3-2 の是正方針で、**MVファースト原則を守ったまま**リファクタリングする（新しい ViewModel を足して解決しない）。
- 修正後は同じ条件で再計測し、修正前後の値を記録する。

## フェーズ4: PR 証跡レポートの出力
`docs/qa/autonomous/<YYYYMMDD>/report.md` に保存する（PR本文には要約とリンクを載せる）。

```markdown
# iOS 自律検証レポート
## 実行環境
- 日付 / コミットSHA / スキーム / ビルド構成:
- シミュレータ（端末・OS）:
- 実行エージェント（Antigravity / Codex）とモデル:
- 所要時間（フェーズ1〜4）:

## 判定サマリー
- 判定: PASS / CONDITIONAL / FAIL（Critical: n / Major: n / Minor: n）
- 未検証の起動引数・環境: なし / あり（理由: ）

## UX/UI 改善点（修正前後）
| 画面 | 条件 | 指摘ID | 内容 | Before | After |
|---|---|---|---|---|---|
| RecipeList | Dark+AX5 | UI-4 | 金額が見切れる | before/RecipeList_dark_ax5.png | after/RecipeList_dark_ax5.png |

## 状態別検証結果
| 起動引数 / 環境 | 結果 | 主な指摘 | 証跡 |
|---|---|---|---|

## 処理時間メトリクス（中央値, ms）
| イベント | 条件 | 閾値 | Before | After | 変化 |
|---|---|---|---|---|---|
| search | MockHeavyData | 200 | 182 | 61 | -66% |

## XCTMetric
| Metric | フロー | ベースライン | 今回 | 判定 |
|---|---|---|---|---|

## 残課題（Minor / 見送り）
- 内容 / 理由 / 対応予定:

## 人間が実機で最終確認すべき項目
- [ ] 主要アニメーション・画面遷移・スクロールの滑らかさ（ProMotion 120Hz 機と 60Hz 機）
- [ ] Haptics（触覚フィードバック）の強さとタイミング
- [ ] プッシュ通知・ローカル通知の受信、タップ時の遷移、バックグラウンド復帰・長時間放置後の状態
- [ ] カメラ / GPS / マイク / Face ID などの実機固有機能と権限ダイアログ
- [ ] 実回線（低速・切断・切替）での挙動、実機での処理時間の最終合否
- [ ] 本番に近い StoreKit / TestFlight 環境での購入・復元
- [ ] 横画面（シミュレータで検証できなかった場合）
```

- 「人間が実機で最終確認すべき項目」は、アプリに該当機能が無い行を削除し、シミュレータで判定できなかった項目を追加してから出す。この一覧を `create_qa_checklist.md` で作る人間用チェックリストの重点項目として引き継ぐ。
- スクリーンショットはモックデータで撮ったものに限る。
- **30日試行ログへの記録（試行期間中）:** `docs/operations/external_skill_30day_evaluations.md`（SkillsBase側、評価期限: `2027-01-20`）へそのまま転記できる評価サマリー（実施日・対象アプリ名・所要時間・検出/修正件数 Critical/Major/Minor・実機確認項目数・ツール失敗や再試行回数・所見）を最終回答末尾へ出力する。同一ワークスペースに `SkillsBase` リポジトリが存在する場合は、承認を得て直接追記する。

## 完了条件
- フェーズ1〜4がすべて完了し、`report.md` が保存されている。
- Critical / Major が0件である（残っている場合は判定を FAIL とし、理由と是正計画を書く）。
- 起動引数4種とダークモード・文字最大の検証が実施済みである（該当しない機能は N/A と理由を記載）。
