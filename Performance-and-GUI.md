# Performance and GUI

## ソルバー高速化の考え方

実装では、次の経路を段階的に最適化しています。

- factor間のmesh、拘束、自由DOF、疎行列pattern、load/MPC cache
- 微小変形、大変形、圧密、u-p、軸対称、dynamicのStepCache
- sparse direct-fillとreduced matrix cache
- 内力と接線剛性の同時組立
- 塑性状態・初期応力の配列化
- QUAD4/QUAD8/TRI、pressure/Biot/massのbatch/Numba経路
- Mohr-Coulombのregularized projectionとactive-set
- SRM trialの軽量postprocess、lookahead、worker自動設定

## 計測ルール

次の時間を分けて記録します。

- cold/warmup
- solver
- assembly
- linear solve
- postprocess
- report/I/O
- SRM trial overhead

速くなってもFOS bracket、trial採用順、残差、反復数、fallback件数が変わる場合は、単なる最適化ではなく数値アルゴリズム変更として検証します。

## GUIの大規模モデル対策

- プレビューをdebounceし、設定hashでmeshと診断を再利用
- 結果CSVを全量Widget化せず、モデル方式とページングを使用
- 大規模meshはLOD描画を使用
- HTML/PDF/result viewを遅延生成
- 解析中は操作を制限し、協調キャンセルを優先
- 結果画面は判定サマリを中心にし、詳細データは必要時に開く

## 実務上の注意

小規模モデルではcache構築費が効果を上回ることがあります。GUI、CLI、batch、worker=1、worker=autoを分けてベンチマークしてください。
