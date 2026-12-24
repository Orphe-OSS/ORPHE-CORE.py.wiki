> [!WARNING]
> **このライブラリは非推奨になります。** 今後は、ORPHE CORE と ORPHE INSOLE の両方に対応した後継の [ORPHE-CORE-INSOLE.py](https://github.com/Orphe-OSS/ORPHE-CORE-INSOLE.py) をご利用ください。
>
> 既存のコードは、`from orphe_core import Orphe` を `from orphe_core_insole.compat.orphe_core import Orphe` に変えると移行できます。

このページではORPHE-CORE.pyを利用したデータサイエンス入門やケーススタディを記載していきます。

## ORPHE-CORE.pyを始める
もしあなたがまだORPHE-CORE.pyのリポジトリにあるREADMEを読んでいなければ、まずそこから始めてください。ORPHE-CORE.pyを動作させるために必要な情報や事例の情報が記載されています。手元でコアモジュールに接続してセンサデータが取得できるように準備しておきましょう。
 * [githubのREADME](https://github.com/Orphe-OSS/ORPHE-CORE.py)
 * [ORPHE-CORE.py APIドキュメント](https://orphe-oss.github.io/ORPHE-CORE.py/api/orphe_core.html)

## データサイエンス入門：ORPHEとDNN
ORPHE-CORE.py を通じてデータサイエンス入門を学習します。せっかくpythonを利用するので、データの取得、表示、処理までの一連の流れをpythonの便利なライブラリを利用して実践的にデータサイエンスを学んでいきます。対象とするOSはmacOSです．教材は以下の流れで進んでいきます．

00. [環境構築](https://github.com/Orphe-OSS/ORPHE-CORE.py/wiki/00.%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)  [[動画](https://youtu.be/aqbtjy6-xX8?si=u5bDYey8zS8hvh2Y)]
01. [基本ライブラリ， Matplotlib, Pandas, Numpyの入門](https://github.com/Orphe-OSS/ORPHE-CORE.py/wiki/01.%E5%9F%BA%E6%9C%AC%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA)  [[ 動画 ](https://youtu.be/sdIjYua29Xg?si=R_ZrF5qCWVV8L1vO)]
02. [データを生成してグラフを描画する](https://github.com/Orphe-OSS/ORPHE-CORE.py/wiki/02.%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E7%94%9F%E6%88%90%E3%81%97%E3%81%A6%E3%82%B0%E3%83%A9%E3%83%95%E3%82%92%E6%8F%8F%E7%94%BB%E3%81%99%E3%82%8B)
03. [CSVデータからグラフを描画する](https://github.com/Orphe-OSS/ORPHE-CORE.py/wiki/03.CSV%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%8B%E3%82%89%E3%82%B0%E3%83%A9%E3%83%95%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)
04. [ニューラルネットの基礎知識](https://github.com/Orphe-OSS/ORPHE-CORE.py/wiki/04.%E3%83%8B%E3%83%A5%E3%83%BC%E3%83%A9%E3%83%AB%E3%83%8D%E3%83%83%E3%83%88%E3%81%AE%E5%9F%BA%E7%A4%8E%E7%9F%A5%E8%AD%98)
05. [tensorflowのインストール](https://github.com/Orphe-OSS/ORPHE-CORE.py/wiki/05.tensorflow%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
06. [時系列データの予測（サイン波編）](https://github.com/Orphe-OSS/ORPHE-CORE.py/wiki/06.%E6%99%82%E7%B3%BB%E5%88%97%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BA%88%E6%B8%AC%EF%BC%88%E3%82%B5%E3%82%A4%E3%83%B3%E6%B3%A2%E7%B7%A8%EF%BC%89)
07. [時系列データの予測（CSV編）](https://github.com/Orphe-OSS/ORPHE-CORE.py/wiki/07.%E6%99%82%E7%B3%BB%E5%88%97%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BA%88%E6%B8%AC%EF%BC%88CSV%E7%B7%A8%EF%BC%89)
08. [時系列データの予測（リアルタイム編）](https://github.com/Orphe-OSS/ORPHE-CORE.py/wiki/08.%E6%99%82%E7%B3%BB%E5%88%97%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BA%88%E6%B8%AC%EF%BC%88%E3%83%AA%E3%82%A2%E3%83%AB%E3%82%BF%E3%82%A4%E3%83%A0%E7%B7%A8%EF%BC%89)

## OSCでアプリケーション連携
コアモジュールをpythonやjs以外の様々な開発プラットフォームで利用したい場合、それぞれの開発プラットフォームやIDE、言語に合わせてライブラリを記述するのはあまり現実的とは言えません。そこでこではOSC通信を利用することで様々な開発プラットフォームで手軽にコアモジュールの値を取得することを目指します。

`osc.py`を実行して、コアモジュールからの取得データをローカルネットワーク内に送信して、それを別アプリケーションで受信します。`osc.py`がHUB的な役割を果たすことで様々なアプリケーションで簡単にコアモジュールの値を取得することができます。`osc.py`では加速度センサ値のみを送信していますので、用途に合わせて必要なデータを中継してあげてください。

```python
pip install python-osc
python osc.py
```
を実行した上で、それぞれのアプリケーションからOSCの受信を行ってください。


* [UNITYでOSC](https://github.com/Orphe-OSS/ORPHE-CORE.py/wiki/UNITY%E3%81%A7OSC)
* [touchDesignerでOSC](https://github.com/Orphe-OSS/ORPHE-CORE.py/wiki/touchDesigner%E3%81%A7OSC)