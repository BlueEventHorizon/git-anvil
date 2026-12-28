# Changelog

## [0.1.4] - 2026-12-28

### anvil

- **feat**: create-issue の Bug Report で、不具合が起きた対象のバージョンを記載するようにした（対象がバージョンを持たないときは記載しない）
- **fix**: create-pr が、ベースブランチとの比較に `origin/<base>` を優先して使うようにした（ローカルのベースブランチが古いと、取り込み済みのコミットが PR のタイトル・本文の材料に混ざっていた）（#2）
- **docs**: create-issue の `--repo` の書式の表記を `[HOST/]<owner>/<repo>` にした

### marketplace

- **chore**: anvil 0.1.4 のリリースに伴い marketplace バージョンをバンプ

## [0.1.3] - 2026-11-25

### anvil

- **fix**: commit が、コミット対象外の変更（自分が作成していないファイルの追加・修正）を黙って除外・放置しないようにした。commit の後に残った変更を一覧し、別の commit に含めるか残すかを利用者が決める（Phase 4.5 を新設）。push の確認は、すべての commit が終わった後の 1 回にした

### marketplace

- **chore**: anvil 0.1.3 のリリースに伴い marketplace バージョンをバンプ

## [0.1.2] - 2026-11-17

### anvil

- **feat**: commit で Issue の修正をコミットしたとき、PR の作成と、PR 本文への `Closes #N` の記載を促すようにした
- **fix**: commit が、ステージ済みの差分の本文を script の出力に含めず、ファイルへ書き出すようにした（差分が大きいと出力が途中で切り捨てられ、差分の後ろにあるブランチの判定を読めなくなっていた）
- **docs**: create-pr の script の説明にある Phase 番号を、SKILL.md の現在の Phase 構成に合わせた

### marketplace

- **chore**: anvil 0.1.2 のリリースに伴い marketplace バージョンをバンプ

## [0.1.1] - 2026-10-29

### anvil

- **feat**: create-issue に `--repo [HOST/]OWNER/REPO` を追加。カレントリポジトリ（`origin`）と異なる起票先は、起票前に確認し、プレビューに作成先を表示する
- **feat**: commit / create-pr / create-issue の git・gh 操作を script にまとめ、`allowed-tools` を script の呼び出しに絞った。起動後の操作で許可の確認が出ない
- **feat**: PR 本文・Issue 本文・コミットメッセージを、`Write` で `.temp/anvil/<skill>/` に書いてから渡すようにした（引用符・バッククォート・`$` を含んでも壊れない）
- **feat**: create-issue で、内容がすでに会話にあるときは全項目の下書きをまとめて承認できるようにした
- **fix**: create-pr が CI を照会するリポジトリを、作成された PR の URL から取るようにした（fork で upstream に PR が作られた場合に、別リポジトリを照会していた）
- **fix**: gh に渡すリポジトリを、`github.com` でもホスト付き（`HOST/OWNER/REPO`）で渡すようにした（`GH_HOST` 等の既定ホストで別ホストと解釈されるのを防ぐ）
- **fix**: script のパスを引用符で囲み、空白を含む配置先でも実行できるようにした
- **fix**: commit が、`develop` / `main` / `master` のいずれにいても保護ブランチとして警告するようにした（create-pr と同じ判定）
- **fix**: commit のメッセージを、ステージ対象を確定した後に生成するようにした
- **破壊的変更**: `.git_information.yaml` を廃止した。ベースブランチは引数 → `develop` → `main` → `master` の順で決まる

### marketplace

- **chore**: anvil 0.1.1 のリリースに伴い marketplace バージョンをバンプ
