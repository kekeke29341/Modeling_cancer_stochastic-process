# がん増殖の確率モデルと Black-Scholes のメモ

2014–2017 年の実験ノートをコードにしたものです。がん細胞の状態を格子上で進めるモデルと、オプション価格の Black-Scholes 式が同じツリーに入っています。臨床モデルでも金融モデルでもありません。保守していません。Python 2 と当時の PIL（`import Image`）です。

## ファイル

- `cancer_model.py` `cancer_model_1-2.py` `2_cancer_model.py` 状態と色の対応を持った増殖モデル。累積正規分布の近似（Black-Scholes で使う CND）も同じファイルにあります
- `black_sholes.py` Black-Scholes（ファイル名は Scholes の綴り違いのまま）
- `ca10.png` `ca11.png` `ca12.png` 出力例

実行は各ファイルの末尾を直接動かします。パラメータはソース内の定数です。
