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

## Pandas
Pandasは、Pythonプログラミング言語でデータ解析とデータ操作を容易に行うための強力なライブラリです。Pandasは、特にラベル付きのデータ構造とデータ解析ツールを提供し、データサイエンスや機械学習のプロジェクトで広く使用されています。

### なぜ Pandas？
Pandasの名前の由来は、「パネルデータ」（panel data）と「Pythonデータ解析ライブラリ」（Python data analysis library）の組み合わせから来ています。この名称は、Pandasが構造化データを操作し、解析するための強力なツールセットを提供することを示しています。

### Pandasの簡単な使い方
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

### CSVファイルの読み込み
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