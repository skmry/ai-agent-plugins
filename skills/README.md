# skills — カスタムスキル集

このリポジトリで独自に開発・管理するスキル。  
upstream（awesome-copilot）から持ってくるスキルは [`docs/upstream-skills.md`](../docs/upstream-skills.md) を参照。

---

## product-discovery

漠然としたアイデアを動くモックアップとして形にするためのスキル群。

| スキル | 用途 |
|-------|------|
| [`mockup-discovery`](./product-discovery/skills/mockup-discovery/SKILL.md) | 壁打ち→仮説合意→スコープ→スタック→ビルドリストを生成（計画フェーズ） |
| [`build-mockup`](./product-discovery/skills/build-mockup/SKILL.md) | ビルドリストをもとにコードスタックでモックアップを実装（実装フェーズ） |
| [`mockup-prompt-gen`](./product-discovery/skills/mockup-prompt-gen/SKILL.md) | Lovable / bolt.new / v0 向けプロンプトを生成（AIツールスタック専用） |

詳細は [`product-discovery/README.md`](./product-discovery/README.md) を参照。
