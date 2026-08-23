# GeoFEM 2D Wiki

GeoFEMは、地盤解析向けの2次元有限要素法ソルバーとPySide6 GUIです。

For an English introduction, see [[English Overview]]. The repository README is the primary English project document; the detailed Wiki pages below are currently maintained primarily in Japanese.

## まず読むページ

- [[Getting Started]]: インストールと最初の解析
- [[Solver and Analysis]]: 要素、材料、解析機能、出力
- [[SRM and FOS]]: SRM、FOS、失敗判定、ログの読み方
- [[Validation and Limitations]]: 回帰試験、精度の扱い、既知の制約
- [[Performance and GUI]]: 高速化とGUIの大規模モデル対策
- [[Development and Versioning]]: GitHubでの開発・バージョン管理
- [[English Overview]]: English project overview and engineering cautions

## 現在の基準版

- Version: `v0.1.0`
- Branch: `master`
- 初回基準コミット: `dc7249e18e7fb4e7730f9282bdce590a43727fca`
- プロジェクト本体: [GeO_FEM](https://github.com/tak063495-prog/GeO_FEM)

## 重要な注意

`converged=true` は数値反復が収束したことを示すだけで、FOSの工学的妥当性を単独で保証しません。構成則fallback、正則化、メッシュ、境界条件、荷重経路、failure定義を併せて確認してください。

SRMの結果が `material_fallback_evidence` または `confidence=limited` の場合は、厳格確認が必要な結果として扱います。

## プロジェクト資料

- [README](https://github.com/tak063495-prog/GeO_FEM/blob/master/README.md)
- [開発履歴・失敗分類](https://github.com/tak063495-prog/GeO_FEM/blob/master/development_history_failures_20260821/DEVELOPMENT_FAILURE_HISTORY_JA.md)
- [Case1〜4のYAML](https://github.com/tak063495-prog/GeO_FEM/tree/master/examples)
- [変更履歴](https://github.com/tak063495-prog/GeO_FEM/blob/master/CHANGELOG.md)
