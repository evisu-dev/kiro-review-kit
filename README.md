# Kiro Review Kit

AI code review workflow for Kiro using Hooks, Steering, and static analysis.

## Overview

Kiro の Hooks と Steering を組み合わせた、AIコードレビュー自動化キット。  
コーディング中は静的解析のみ（クレジット消費ゼロ）、レビュー時のみ AI を呼び出す設計。

## Problem

- 静的解析はルールベースの問題しか検出できない
- AI レビューは毎回呼ぶとコストが高く、指摘のブレ（オシレーション）が発生しやすい
- プロジェクトごとにレビュー基準やツールが異なり、設定の手間がかかる

このキットは、静的解析と AI レビューを段階的に組み合わせ、コスト効率の高いレビューワークフローを提供する。

## Features

- **lint-on-save** — PHP ファイル保存時に phpstan / pint を自動実行（AI 不使用・クレジット消費ゼロ）
- **AI コードレビュー** — 手動トリガーで git diff に対して 1 パスレビュー実行（トリアージ → 修正 → バリデーション）
- **レビュー設定チューニング** — プロジェクト構成を分析して lint コマンド・レビュー基準を自動最適化
- **オシレーション防止** — 同一箇所に対する指摘のブレを検出し、最初の修正を固定
- **Severity 分類** — CRITICAL / IMPORTANT / LOW の 3 段階トリアージ（LOW は無視）

## Architecture

```
.kiro/
├── hooks/
│   ├── lint-on-save.kiro.hook            # 保存時：静的解析実行（runCommand）
│   ├── ai-code-review.kiro.hook          # 手動：AIレビュー1パス（askAgent）
│   └── review-setup-tuning.kiro.hook     # 手動：設定自動最適化（askAgent）
└── steering/
    └── review-guidelines.md              # レビュー基準・Severity定義・バリデーション基準
```

| Component | Trigger | Type | Cost |
|-----------|---------|------|------|
| lint-on-save | ファイル保存 | runCommand | Zero |
| AI Code Review | 手動ボタン | askAgent | AI credits |
| Setup Tuning | 手動ボタン（初回1回） | askAgent | AI credits |

## Design Decisions

- **段階的コスト設計** — 日常的な保存時はAIを呼ばず静的解析のみ実行。AIコストはレビュー時にのみ発生
- **1パス完結** — レビュー → トリアージ → 修正 → バリデーションを1回のAgent呼び出しで完結。指摘が残れば手動で再実行
- **オシレーション防止の明文化** — Steering に「2回以上の方向転換は最初の修正を採用」と明記し、AI の自己矛盾を防止
- **プロジェクト非依存** — チューニング機能により、Laravel / Node.js / EC-CUBE 等に自動対応

## Setup

```bash
# プロジェクトのルートにコピー
cp -r .kiro/ /path/to/your-project/.kiro/

# Kiro を開き、サイドバーの「レビュー設定チューニング」ボタンを1回押す
# → プロジェクトを分析して lint コマンド・レビュー基準を自動調整
```

### Requirements

- [Kiro](https://kiro.dev/) IDE
- プロジェクトに合わせた静的解析ツール（phpstan, pint, eslint 等）

## Usage

1. **コーディング中** — PHP ファイルを保存するたびに静的解析が自動実行される
2. **レビュー時** — サイドバーの「AIコードレビュー」ボタンを押す
3. **指摘が残っている場合** — 修正後に再度ボタンを押して次のイテレーション実行

## Limitations

- Kiro 専用（他の AI IDE では動作しない）
- レビュー対象は `git diff` の差分のみ（ブランチ全体のレビューではない）
- 最大 3 イテレーションで打ち切り
- Hook のトリガーは Kiro の Hook 仕様に依存

## License

MIT License. See `LICENSE`.
