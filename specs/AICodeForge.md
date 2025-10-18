# AICodeForge

> AI-powered code forge: Craft quality code through AI collaboration and review

## 概要

AICodeForgeは、AI（Claude、ChatGPT）との対話を通じて仕様を確定し、その仕様をもとに高品質なコードを生成・レビューするツールです。

### 核心的な価値
- **仕様確定の効率化**: Claude Codeとの対話で詰めた仕様を永続化
- **AI相互レビュー**: Claude実装 → ChatGPTレビュー → 人間判断 → Claude修正
- **UI/UX重視**: PR風の直感的なインターフェース
- **品質担保**: テストとレビューの二重チェック

---

## Phase 1: 初期実装（今すぐ作る）

### 要件

#### 1. 仕様確定支援
- [ ] Claude Codeとの対話から要件・制約を抽出
- [ ] .clinerules（グランドルール）の参照
- [ ] Claude Codeによる技術要素の自動推論
  - 必要なライブラリ
  - MCPサーバー候補
  - 実装方針
  - データソース連携
- [ ] specs/[name].md へのファイル出力

#### 2. 仕様ファイルの構造
各仕様ファイルには以下を含む：
- 要件（会話から抽出）
- 制約（会話から抽出）
- 技術要素（自動推論 + .clinerules準拠）
  - 必須ライブラリ
  - MCPサーバー
  - 実装方針
- **Phase分け（今すぐ実装 / 将来構想）**
- **設計判断の記録（ADR的）**
- 未確定事項

### 技術スタック

- **UI**: Blazor Hybrid (.NET MAUI)
- **対象OS**: Windows（Phase 1）
- **言語**: C# (.NET 8)
- **パッケージマネージャー**: NuGet

### アーキテクチャ方針

```
AICodeForge/
├── Core/                    # ロジック層（疎結合）
│   ├── SpecExtractor        # 会話→仕様抽出
│   ├── ClaudeClient         # Anthropic API
│   ├── ChatGPTClient        # OpenAI API（Phase 2）
│   ├── ClinerRulesParser    # .clinerules解析
│   └── FileManager          # specs/ 管理
├── UI.Maui/                 # Blazor Hybrid UI
│   ├── Components/
│   ├── Pages/
│   └── Services/
└── Tests/                   # テスト
```

### 技術要素（自動推論）

#### 必須ライブラリ
- [ ] .NET MAUI (Blazor Hybrid)
- [ ] Anthropic.SDK（Claude API）
- [ ] System.Text.Json（JSON解析）
- [ ] Markdig（Markdown処理）

#### データソース
- [ ] .clinerules ファイル（プロジェクトルート）
- [ ] specs/*.md（仕様ファイル群）
- [ ] 会話履歴（Claude Codeのコンテキスト）

#### 実装方針
- **UI/UX最優先**: 直感的で見やすいインターフェース
- **Core/UI分離**: 将来のクロスプラットフォーム対応を見据える
- **テスト駆動**: すべての主要機能にテストを書く
- **疎結合**: 各コンポーネントは独立してテスト可能に

---

## Phase 2以降: 将来構想

### 2.1 クロスプラットフォーム対応

#### Linux/Mac対応
**方針**: ハイブリッド構成

```
Core（共通ロジック）
├── UI Layer（選択可能）
    ├── Blazor Hybrid (MAUI) → Windows/Mac
    ├── Blazor Server (localhost) → Linux
    └── CLI → すべてのOS（自動化用途）
```

#### 段階的実装
1. **Phase 2.1a**: Mac対応（MAUI）
2. **Phase 2.1b**: Linux対応検討
   - オプションA: Blazor Server（localhost:5000）
   - オプションB: Photino（コミュニティプロジェクト）
3. **Phase 2.1c**: CLI版（自動化・CI/CD統合用）

---

### 2.2 AI相互レビューシステム

**目的**: AI出力の品質向上

#### ワークフロー

```
1. Claude Code が実装
   ↓
2. Git ブランチ作成（feature/xxx）
   ↓
3. PR風UI表示（Blazor Hybrid）
   - Diff表示（変更内容）
   - 行単位でコメント可能
   ↓
4. ChatGPT が自動レビュー
   - 具体的な行にコメント付与
   - .clinerules に基づいた指摘
   - spec.md との整合性チェック
   ↓
5. 人間が最終判断
   - ChatGPTのコメントを確認
   - 自分でもコメント追加
   - 承認 or 修正依頼
   ↓
6. Claude が自動修正
   - レビューコメントに基づいて修正
   - 再度コミット
   ↓
7. （必要なら）再レビュー
   ↓
8. 承認後マージ・コミット
```

#### UI/UX

**PR風Diff表示:**
```
┌─────────────────────────────────────┐
│ File: src/SpecHelper.cs             │
├─────────────────────────────────────┤
│ 42  - old line                      │
│ 43  + new line                      │
│     💬 ChatGPT: "この部分、nullチェック│
│        が必要では？"                 │
│     💬 You: "確かに。修正して"      │
├─────────────────────────────────────┤
│ [Approve] [Request Changes]         │
└─────────────────────────────────────┘
```

**重視するポイント:**
- コードとコメントの視覚的な紐付け
- どの行について話しているか一目瞭然
- PR形式に慣れた開発者に直感的
- レビュー履歴の永続化

#### 技術要素

##### 必須ライブラリ
- [ ] DiffPlex（Diff表示・解析）
- [ ] OpenAI SDK（ChatGPTレビュー）
- [ ] Anthropic SDK（Claude修正）
- [ ] LibGit2Sharp（Git操作）

##### アーキテクチャ
- Git ブランチベースのレビュー
- Blazor HybridでPR風UI
- JSON形式でレビューコメント管理
- スレッド形式のコメント機能

##### データフロー
```
Git Diff → Review UI → ChatGPT API
    ↓           ↓           ↓
  コード      表示      レビューコメント
    ↓           ↓           ↓
人間判断 → Claude API → 修正コード
    ↓
  マージ
```

#### 段階的実装
1. **Phase 2.2a**: Diff表示UI（Blazor）
2. **Phase 2.2b**: ChatGPT統合（自動レビュー）
3. **Phase 2.2c**: レビューコメント機能（スレッド）
4. **Phase 2.2d**: Claude自動修正
5. **Phase 2.2e**: 承認フロー・Git統合

#### レビューのスコープ
- 変更部分のみレビュー（Diffベース）
- .clinerules準拠チェック
- spec.md との整合性確認
- コーディング規約違反検出
- バグ・パフォーマンス問題の指摘

---

### 2.3 テスト統合

#### 方針
- **テストが最終判定**
- AIレビューは補助的役割
- テストが通らなければマージ不可

#### ワークフロー拡張
```
Claude実装 → テスト自動生成 → テスト実行
    ↓              ↓              ↓
ChatGPTレビュー → テスト追加提案 → 再実行
    ↓              ↓              ↓
人間判断 → 承認 → すべてのテスト合格 → マージ
```

---

## 設計判断の記録（ADR）

### なぜ MAUI 先行か
- **理由**: 開発環境がWindows
- **利点**: 自分が使うツール、最速でプロトタイプ作成
- **将来**: Linux対応は後でも間に合う（Blazorコンポーネント再利用可能）

### なぜ Core/UI 分離か
- **理由**: 将来のクロスプラットフォーム対応
- **利点**: CLI化の可能性、テスタビリティ向上
- **コスト**: 初期実装がやや複雑だが、長期的には有利

### なぜ PR風UIか
- **理由**: コードとコメントの視覚的紐付けが最重要
- **利点**: 既存ワークフロー（GitHub PR）に近く直感的
- **代替案**: 単純なテキストレビュー → 却下（視認性が低い）

### なぜ人間を最終判断に含めるか
- **理由**: AI同士だけで完結させるのはリスクが高い
- **利点**: 安心感、品質の最終担保
- **将来**: 信頼性が上がれば自動承認も検討

### なぜ ChatGPT と Claude を両方使うか
- **理由**: 異なるモデルでレビューすることでバイアスを相殺
- **利点**: 多角的な視点、品質向上
- **コスト**: API料金増加 → 許容範囲

---

## 開発ルール（.clinerules）

```markdown
# AICodeForge プロジェクトルール

## 技術スタック
- 言語: C# (.NET 8)
- UI: Blazor Hybrid (.NET MAUI)
- パッケージマネージャー: NuGet

## 必須制約
- パフォーマンス: すべてのUI操作は100ms以内に応答
- メモリ: 軽量動作を心がける（常駐アプリとして）
- エラーハンドリング: すべての非同期処理にtry-catchを必須

## コーディング規約
- ファイル名: PascalCase（C#標準）
- 名前空間: AICodeForge.[Layer].[Feature]
- 非同期メソッド: 必ずAsync接尾辞
- テスト: すべての公開メソッドに対してテストを書く

## アーキテクチャ
- Core/UI分離を厳守
- 依存性注入（DI）を活用
- インターフェースで抽象化

## 使用推奨ツール
- ログ: Serilog
- HTTP client: HttpClient（IHttpClientFactory経由）
- テスト: xUnit + FluentAssertions
- Markdown: Markdig
- JSON: System.Text.Json

## 禁止事項
- Console.WriteLine 禁止（Serilogを使用）
- ハードコードされたパス禁止（設定ファイル使用）
- 同期的なファイルI/O禁止（非同期必須）
```

---

## 未確定事項

### Phase 1
- [ ] スラッシュコマンド `/save-spec` の実装方法
  - Claude Code拡張？ 独立ツール？
- [ ] 仕様ファイルのテンプレート詳細
- [ ] .clinerules の読み込みタイミング

### Phase 2
- [ ] Linux対応の具体的な方法（Blazor Server vs Photino）
- [ ] ChatGPTレビューの詳細度設定（全行 vs 重要部分のみ）
- [ ] 承認後の自動マージ vs 手動コミット
- [ ] レビュー終了条件の詳細（何回まで往復するか）
- [ ] API料金の許容範囲

---

## 次のステップ

1. ✅ このspec.mdの作成
2. ⬜ .clinerules の作成
3. ⬜ AICodeForge プロジェクト初期化（.NET MAUI）
4. ⬜ Core層の基本構造実装
5. ⬜ 最初の機能実装（仕様抽出エンジン）
