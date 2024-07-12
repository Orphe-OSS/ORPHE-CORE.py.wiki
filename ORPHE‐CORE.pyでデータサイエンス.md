ORPHE-CORE.pyを利用してモーションデータを解析する研究手法の基礎を身につけることを目的としています。

## Matplotlib
Matplotlibは、Pythonで2次元のプロットやグラフを作成するための強力なライブラリです。科学技術計算、データ解析、機械学習の分野で広く使用されています。以下にMatplotlibの特徴や基本的な使い方について説明します。

### 基本的な使い方
```python
import matplotlib.pyplot as plt

# データの準備
x = [1, 2, 3, 4, 5]
y = [2, 3, 5, 7, 11]

# プロットの作成
plt.plot(x, y)

# グラフのタイトルとラベル
plt.title("Simple Line Plot")
plt.xlabel("X Axis")
plt.ylabel("Y Axis")

# グラフの表示
plt.show()
```