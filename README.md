# skills

## 入れ方

```sh
gh skill install jupemara/skills merge-pr --agent claude-code --scope user
gh skill install jupemara/skills handan --agent claude-code --scope user
```

## マージ先の repository に要る GitHub の設定

- 自動マージの許可 (`allow_auto_merge`)
- 必須の検査. 無い repository では, `--auto` は検査を待たずにマージする
- 「Require branches to be up to date before merging」
- マージコミットの許可 (`allow_merge_commit`)
