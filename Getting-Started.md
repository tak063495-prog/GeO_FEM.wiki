# Getting Started

## 必要環境

- WindowsまたはPythonが動作する環境
- Python 3.10以上
- 必須: NumPy、SciPy、Numba、PyYAML
- GUI利用時: PySide6

依存関係はリポジトリの `requirements.txt` と `requirements-lock.txt` を参照してください。

## リポジトリ取得と依存関係

```powershell
git clone https://github.com/tak063495-prog/GeO_FEM.git
cd GeO_FEM
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements-lock.txt
```

別PCや既存の作業コピーを最新化する場合:

```powershell
git switch master
git pull --ff-only origin master
```

リモート名を `GeOFEM` にする場合は、次のようにcloneします。

```powershell
git clone -o GeOFEM https://github.com/tak063495-prog/GeO_FEM.git
cd GeO_FEM
git pull --ff-only GeOFEM master
```

既存cloneでは次の一度だけで変更できます。

```powershell
git remote rename origin GeOFEM
git pull --ff-only GeOFEM master
```

Wikiだけを取得する場合:

```powershell
git clone https://github.com/tak063495-prog/GeO_FEM.wiki.git
cd GeO_FEM.wiki
git pull --ff-only origin master
```

GUIを起動する場合は、依存関係の準備後に次を実行します。

```powershell
run_gui.bat
```

## CLIで最初の解析

```powershell
python -m geofem_app.cli solve examples\plane_strain_quad4_bbar.yaml --out runs\sample_quad4
```

解析後は `summary.json`、`run.log`、CSV、VTKなどを出力先で確認します。HTML/PDF/result viewはGUIまたは明示的な帳票生成時に遅延生成される設定があります。

## 入力エラーの確認

解析前診断だけを実行する場合:

```powershell
python -m geofem_app.cli diagnose examples\plane_strain_quad4_bbar.yaml
```

節点セット、要素接続、境界条件、材料参照が不整合な場合は、解析前に修正してください。

## Case1〜4

SRM例題は `examples/` にあります。Case1〜4の計算時間はCPU、Numba warmup、I/O、worker設定で大きく変わるため、YAML、Git commit、worker policy、実行環境を結果と一緒に保存してください。
