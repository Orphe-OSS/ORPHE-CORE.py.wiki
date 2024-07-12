ORPHE-CORE.pyを利用してモーションデータを解析する研究手法の基礎を身につけることを目的としています。必ずサンプルコードは手元で実行しながら動作を確認していきましょう。

# Matplotlib
Matplotlibは、Pythonで2次元のプロットやグラフを作成するための強力なライブラリです。科学技術計算、データ解析、機械学習の分野で広く使用されています。以下にMatplotlibの特徴や基本的な使い方について説明します。

## 基本的な使い方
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

# Pandas
Pandasは、Pythonプログラミング言語でデータ解析とデータ操作を容易に行うための強力なライブラリです。Pandasは、特にラベル付きのデータ構造とデータ解析ツールを提供し、データサイエンスや機械学習のプロジェクトで広く使用されています。

## なぜ Pandas？
Pandasの名前の由来は、「パネルデータ」（panel data）と「Pythonデータ解析ライブラリ」（Python data analysis library）の組み合わせから来ています。この名称は、Pandasが構造化データを操作し、解析するための強力なツールセットを提供することを示しています。

## Pandasの簡単な使い方
```python
import pandas as pd

# データフレームの作成
data = {
    'name': ['Alice', 'Bob', 'Charlie'],
    'age': [25, 30, 35],
    'city': ['New York', 'San Francisco', 'Los Angeles']
}

df = pd.DataFrame(data)

# データの表示
print(df)

# データのフィルタリング
adults = df[df['age'] >= 30]
print(adults)

# グルーピングと集計
grouped = df.groupby('city').mean()
print(grouped)
```

## CSVファイルの読み込み
```python
import pandas as pd

# CSVファイルを読み込む
df = pd.read_csv('example.csv')

# データフレームの最初の5行を表示
print("DataFrameの最初の5行:")
print(df.head())

# age列の値が30以上の行をフィルタリング
adults = df[df['age'] >= 30]
print("\nage列の値が30以上の行:")
print(adults)

# city列でグループ化し、各グループの年齢の平均を計算
grouped = df.groupby('city')['age'].mean()
print("\n各都市の年齢の平均:")
print(grouped)
```

example.csv
```
name,age,city
Alice,25,New York
Bob,30,San Francisco
Charlie,35,Los Angeles
David,40,New York
Eve,22,San Francisco
```

# NumPyとは
NumPyは、Pythonプログラミング言語における科学計算を支援するためのライブラリです。ベクトルや多次元配列（行列）などの効率的な操作が可能になるだけでなく、高速に演算処理を行ってくれます。この他にも様々な機能がありますが、NumPy、Matplotlib（グラフ作成）、Pandas（データ解析やCSV読み込み等）を組み合わせることで、実験時における様々な解析処理やレポートを作成することができます。

以下はNumPyの基本的な使用例です
```
import numpy as np

# 配列の作成
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

# 配列の要素ごとの演算
c = a + b
print(c)  # 出力: [5 7 9]

# 行列の作成と演算
matrix1 = np.array([[1, 2], [3, 4]])
matrix2 = np.array([[5, 6], [7, 8]])

matrix_sum = matrix1 + matrix2
print(matrix_sum)
# 出力:
# [[ 6  8]
#  [10 12]]

# 行列の積
matrix_product = np.dot(matrix1, matrix2)
print(matrix_product)
# 出力:
# [[19 22]
#  [43 50]]
```