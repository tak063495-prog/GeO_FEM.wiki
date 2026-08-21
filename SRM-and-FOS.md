# SRM and FOS

## FOSとは

SRMでは、粘着力や摩擦強度などの材料強度をfactorで低減し、安定・不安定の境界から安全率を推定します。GeoFEMはstable factor、failed factor、bracket、factor toleranceを結果へ保存します。

## 探索モード

- `auto`: 診断ログを使って探索を効率化
- `adaptive bracket`: 粗探索後に境界を絞り込む
- `bisection`: stable/failed bracketを二分
- `lookahead`: 先読みを並列実行するが、採用順序は維持
- `strict confirmation`: factor toleranceを狭くして厳格確認

高速探索のtrialが完了した順番でFOSに採用されることはありません。`preserve_decision_order=true` を基準に、従来のfactor採用順序を維持します。

## 失敗trialの扱い

非収束trialは、次の状態を分けて扱います。

- 物理的なfailure候補
- 数値非収束
- 追加確認が必要な不確定trial
- ユーザー中断・協調キャンセル
- 先読みしたが判定に未使用のtrial

`plastic_ratio`だけでfailureを決めず、次の診断指標を併用します。

- `last_accepted_load_factor`
- `accepted_increment_count`
- `cutback_count`、`final_step_size`
- Newton反復数、line search減少数
- 残差減少率、最終残差
- 塑性率、最大/平均/上位percentile塑性ひずみ
- plastic clusterの連結性と境界到達
- `min_det_j`、変位、仕事比

## 信頼度

`factor_of_safety_status=material_fallback_evidence`、`factor_of_safety_confidence=limited`、`material_fallback_verification_required=true` の結果は、収束していても厳格確認前の値です。

論文値との差は、まず材料定数、メッシュ、境界条件、荷重経路、構成則、failure定義を分離して検証します。論文値への一致を自動的な正解条件にはしません。

## 推奨手順

1. まず `auto` で広い範囲を探索
2. stable/failed bracketと診断ログを確認
3. 同じYAMLをworker=1でstrict confirmation
4. `factor_tol`、fallback、regularization、残差、mesh qualityを記録
5. 最終報告にはFOSだけでなく、bracketとconfidenceを併記
