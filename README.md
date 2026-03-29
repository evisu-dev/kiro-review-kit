# kiro-review-kit

Kiro向けのAIコードレビュー自動化キット。Hooks + Steering で構成。

## 構成

```
.kiro/
  hooks/
    lint-on-save.kiro.hook          # PHPファイル保存時に静的解析（クレジット消費ゼロ）
    ai-code-review.kiro.hook        # 手動トリガーでAIレビュー1パス実行
    review-setup-tuning.kiro.hook   # プロジェクト構成を分析して設定を自動最適化
  steering/
    review-guidelines.md            # レビュー基準（severity分類、オシレーション防止等）
```

## 導入手順

1. `.kiro/` ディレクトリをプロジェクトにコピー
2. サイドバーの「レビュー設定チューニング」ボタンを1回押す
3. Kiroがプロジェクトを分析して設定を自動調整
4. 以降はコーディング中はlintが自動で走り、レビュー時は「AIコードレビュー」ボタンを押すだけ

## 設計方針

- コーディング中: `runCommand` で静的解析ツールを実行。AIは呼ばない。クレジット消費ゼロ
- レビュー時: `askAgent` でAIレビューを実行。トリアージ→修正→バリデーションを1パスで回す
- チューニング: プロジェクト開始時に1回実行。大きな構成変更時に再実行
