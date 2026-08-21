# Development and Versioning

## 現在のリリース

- `v0.1.0`: 初回基準版
- 初回基準コミット: `dc7249e18e7fb4e7730f9282bdce590a43727fca`
- 現在のmasterには公開向けREADME/CHANGELOG整備コミットが追加されています

## 推奨ワークフロー

### 別PCで更新を取得する

```powershell
git clone https://github.com/tak063495-prog/GeO_FEM.git
cd GeO_FEM
git switch master
git pull --ff-only origin master
```

`origin` ではなく `GeOFEM` というリモート名を使う運用も可能です。

```powershell
git remote rename origin GeOFEM
git pull --ff-only GeOFEM master
```

Wikiリポジトリは本体とは別です。

```powershell
git clone https://github.com/tak063495-prog/GeO_FEM.wiki.git
cd GeO_FEM.wiki
git pull --ff-only origin master
```

### 変更を行う

1. `master`から作業ブランチを作成
2. 変更理由と対象範囲を明確にして実装
3. 対象テスト、必要なら全回帰を実行
4. 性能変更はcold/warm、solver/post/I/O、worker=1/autoを記録
5. 数値変更はFOS bracket、残差、反復数、fallback、failure classを比較
6. 変更の効果を説明するcommit messageでcommit
7. GitHubへpushしてレビュー
8. リリース時に `geofem_app/__init__.py` のversionを更新し、同じ番号の `vX.Y.Z` tagを作成

## 生成物の扱い

ソース、テスト、YAML、設計資料はGitで管理します。`runs/`、`outputs/`、`build/`、`dist/`、仮想環境などは通常コミットしません。

配布exe、Caseの大きな結果、PDF/VTK一式はGitHub Release assetまたは別Zipにし、使用したYAML、commit、環境情報、summary、analysis_logを添付します。

## 失敗と未解決事項

失敗を隠さず、次の状態を区別して記録します。

- fixed: 修正済みで回帰確認済み
- mitigated: 改善済みだが実ケースや別環境の確認が必要
- open: 仕様・数値・再現性の検証が残る
- blocked: 外部仕様、権限、入力資料などが不足

履歴の参照には、リポジトリ内の `development_history_failures_20260821/` を使います。
