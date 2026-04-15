# solo-dev-guardrails

個人開発向けに、設計・実装・品質・セキュリティの「暴走」を防ぐための
Codex 用ガードレール集です。

この Plugin は、AI に自由を与えつつ、
**致命的な判断ミスだけを確実に止める**ことを目的としています。

---

## これは何か

solo-dev-guardrails は、以下を前提にした開発支援フレームワークです。

- 個人開発・少人数開発が前提
- 完璧さより「作り切れること」を重視
- 将来の自分が読み返して理解できることを最優先
- AI を全面的に信用しない（止める構造を持つ）

設計思考は Claude Code、
実装・検証は Codex、
判断基準はこの Plugin が提供します。

---

## インストール方法

Codex から marketplace 経由で使う場合は、ローカル plugin として配置します。

### 1. plugin をローカルに clone する

```bash
mkdir -p ~/plugins
git clone https://github.com/you0222/solo-dev-guardrails.git ~/plugins/solo-dev-guardrails
```

### 2. marketplace 設定を作成する

`~/.agents/plugins/marketplace.json` を作成し、以下を書きます。

```json
{
  "name": "local-marketplace",
  "interface": {
    "displayName": "Local Plugins"
  },
  "plugins": [
    {
      "name": "solo-dev-guardrails",
      "source": {
        "source": "local",
        "path": "./plugins/solo-dev-guardrails"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Productivity"
    }
  ]
}
```

### 3. Codex から plugin を有効化する

Codex で marketplace を開き、`Solo Dev Guardrails` をインストールしてください。

### 更新方法

```bash
cd ~/plugins/solo-dev-guardrails
git pull
```

---

## 含まれる Skill

### 設計・実装・品質
- design.review
 後から詰まないかを重視した設計レビュー
- implementation.safe
 壊れにくく、後で直せる実装を行うためのルール
- test.risk-focused
 壊れると致命的な箇所だけを守るテスト・品質チェック

### セキュリティ
- security.design
 設計段階での致命的なセキュリティミスを防ぐ
- security.adversarial
 攻撃者視点での最悪ケース想定
- security.operations
 運用ミス・事故・障害を前提にした被害最小化確認

---

## 使い方（基本フロー）

### 1. 設計・判断（Claude Code）
- 設計・トレードオフ・前提を整理
- docs/CLAUDE_TO_CODEX.md のテンプレを埋める

### 2. 実装・検証（Codex）
- implementation.safe を前提に実装
- 必要に応じて test.risk-focused を使う
- セキュリティが絡む場合は対応する Skill を追加で使う

### 3. 止める必要があるとき
- 設計がおかしい → design.review
- 悪用が怖い → security.adversarial
- 運用事故が怖い → security.operations

---

## Skill の使い分けルール

Skill の使い分け基準は
[`docs/SKILL_SELECTION.md`](docs/SKILL_SELECTION.md) に記載しています。

判断に迷ったら：
> **まず design.review に戻る**

---

## Claude → Codex 受け渡し

設計判断を Codex に渡すときは、
必ず [`docs/CLAUDE_TO_CODEX.md`](docs/CLAUDE_TO_CODEX.md) を使ってください。

これにより：

- 設計と実装が分離される
- Codex が勝手な判断をしなくなる
- 「誰が何を決めたか」が残る

---

## この Plugin の思想

- AI は優秀だが、判断責任は人間にある
- 止まらない AI より、止められる AI
- 自由と安全の両立

---

## ライセンス・扱いについて

この Plugin は [MIT License](LICENSE) で公開しています。

- 個人利用・商用利用・改変・再配布が可能です
- 利用時は LICENSE の内容に従ってください
- 無保証で提供されます
