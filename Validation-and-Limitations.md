# Validation and Limitations

## 回帰テスト

```powershell
python -W error::ResourceWarning -m unittest discover -s tests -p "test_*.py" -v
```

用途別には、FEMコア、SRM、GUI、入力診断、帳票、性能、外部製品監査のテストファイルに分かれています。

## 標準チェック

```powershell
python -m geofem_app.cli doctor --out runs\startup_check
python -m geofem_app.cli api-contracts --out runs\api_contracts
python -m geofem_app.cli benchmarks --out runs\geofem_standard_benchmarks
```

## Case実行の記録

Case1〜4を比較する場合は、次を必ずそろえます。

- 同じGit commitまたはtag
- 同じYAML
- 同じPython、NumPy、SciPy、Numba
- 同じworker policyとthread設定
- 同じmesh、境界条件、材料、荷重経路
- warmup、solver、postprocess、I/Oの経過時間

並列実行時の個別elapsedはCPU競合を含むため、単独実行と分けて解釈します。

## 既知の制約

- 2D plane-strainを中心とした実装で、3D/v26完全互換は対象外
- 商用GeoFEAS/VGFlowとの完全一致は主張しない
- 論文値との一致は自動保証しない
- 構成則fallbackやregularizationが発生したFOSは追加確認が必要
- 大規模GUIの応答性は、メッシュ規模とPC性能に依存
- Native DWG decodingは実装せず、外部変換ポリシーを採用

詳細な失敗履歴は、リポジトリの [開発履歴・失敗分類](https://github.com/tak063495-prog/GeO_FEM/blob/master/development_history_failures_20260821/DEVELOPMENT_FAILURE_HISTORY_JA.md) を参照してください。
