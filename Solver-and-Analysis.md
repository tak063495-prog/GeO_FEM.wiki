# Solver and Analysis

## 対応要素

- `TRI3`
- `TRI6`
- `QUAD4`
- `QUAD8`

積分方式は `FULL`、`SRI`、`B-bar` に対応します。

## 主な解析経路

- 微小変形・平面ひずみ静解析
- 非線形塑性解析
- 大変形解析
- SRM strength reduction
- 圧密・u-p連成
- 軸対称解析
- 動的Newmark解析
- Riks、MPC/Lagrange、interface
- geostatic/K0、excavation/death

## 材料と構成則

弾性材料に加え、Drucker-Prager、Mohr-Coulombなどの塑性経路があります。Mohr-Coulombでは、Numba経路、active-set、regularized projection、Python fallbackの診断情報が記録されます。

## 出力

代表的な出力は次のとおりです。

- `summary.json`: 解析概要、ステージ、FOS、性能、出力ポリシー
- `analysis_log.json/csv`: 解析イベント、SRM trial、失敗診断
- `run.log`: 実行中の進行状況
- CSV: 変位、応力、反力、塑性指標
- VTK: 可視化用結果
- HTML/PDF: 必要時に生成する帳票

## 数値結果の読み方

反復収束、メッシュ品質、構成則fallback、塑性状態、残差、仕事比をまとめて確認します。`summary.json`のFOSだけを抜き出して判断しないでください。
