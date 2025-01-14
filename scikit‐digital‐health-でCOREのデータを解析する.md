このページではpfizerが提供するオープンソース健康解析ソフトウェア（Scikit Digital Health, SKDH）の利用方法を解説します。ORPHEコアはその他のIMUによるデータから解析ができるようになることを目標とします。公式のドキュメントでは最低限の情報しか提供されていないため、ライブラリを利用するには少し事前知識を自分で確認する手間が生じたので、そこでの知見とノウハウのメモとしてもこのページは機能します。

以下にpfizer-opensourceアカウントおよびリポジトリのリンクを載せます。
* https://github.com/pfizer-opensource
* https://github.com/pfizer-opensource/scikit-digital-health/tree/main

# 公式のexample
このライブラリは腰部に取り付けた一つのIMUモジュールデータから歩容解析等の結果を取得することができます。そのためにはサンプルとなるデータの準備が必要です。公式では以下のリンクにてpythonコードとサンプルデータ（cwa）が提供されています。まずは確認してみてください。
 * https://github.com/pfizer-opensource/scikit-digital-health/tree/main/examples

cwaというのはウェアラブルデータではよく利用されるIMU等の複合データを扱うRAW形式のファイルになります。そのままでは中身は閲覧することができません。まずはこのexampleを実行すれば動作感がわかると思っていたのですが、私の環境（macOS, miniforge, M1 Max）では実行すると Segmentation Faultとなります。cwaファイルを読み込んでnp.array()に変換しているライブラリの内部処理が原因だったため、この点は注意が必要です。基本的に元のライブラリをいじらないと回避手段がないですが、メモリ監視を入れることで、実行できることを確認しました。

```.py
import numpy as np
import pandas as pd
from plotly import graph_objects as go
from memory_profiler import profile
import skdh

@profile
def testfn():
    data = skdh.io.ReadCwa().predict(file="example_data.cwa")
    accel_mag = np.linalg.norm(data['accel'], axis=1)
    fig = go.Figure(data=go.Scattergl(x=data['time'][::4] - data['time'][0], y=accel_mag[::4]))
    fig.show()
testfn()
```

実行するとブラウザ上に加速度3軸のユークリッド距離の計算結果が4つ飛ばしで表示されます。example_data.cwaがどの様なデータか説明がないので、一旦このexampleはここまでにしておきます。

## skdh.gait.GaitLumber
skdhにあるGaitLumberというクラスを利用することでさまざまなgait解析が可能になります。以下のページに幾つかのexampleが用意されています。ここでは最初の Run a stand-alone process を利用してみます。コードは次の通りです。

```.py
import skdh

# load your data
time, accel = fn_to_get_data()

# setup and run the gait process. No prediction of gait periods, the entire
# recording/data is assumed to be gait data. Height is subject's height
# in meters
gait = skdh.gait.GaitLumbar()
gait_res = gait.predict(time=time, accel=accel, height=1.8)
```

ここで fn_to_get_data() という関数が定義されていませんが、これは自分で用意する必要があります。返り値として time, accel が戻っていますが、両方ともnp.array()形式になります。
* https://scikit-digital-health.readthedocs.io/en/latest/src/usage.html

このskdhではタイムスタンプと加速度センサ（X,Y,X）が最低限必要となりますので、以下の様な形式でCSVファイルを準備します。これにはORPHE COREを利用して腰部に取り付けたラインにングデータを保存しておいてください。

| timestamp | accX | accY | accZ |
| --------- | ---- | ---- | ---- |
| 1655961857.0050151 | 0.7667431831359863 | -0.0032949820160865784 | -0.01640339009463787 |
|...|...|...|...|
|...|...|...|...|

上記csvファイルを sample.csv とし、次のコードで解析結果をcsvファイルとして取得できます。

```.py
import numpy as np
import pandas as pd
import skdh
import csv

def read_csv_to_arrays(file_name):
    """
    Reads a CSV file and extracts 'timestamp' as a time array and 
    'accX', 'accY', 'accZ' columns as an accel array.
    
    Parameters:
        file_name (str): Path to the CSV file.
        
    Returns:
        time (numpy.ndarray): Array of timestamps as float.
        accel (numpy.ndarray): 2D array of [accX, accY, accZ] as floats.
    """
    time = []
    accel = []
    
    with open(file_name, mode='r') as file:
        reader = csv.DictReader(file)
        for row in reader:
            # Append 'timestamp' as float
            time.append(float(row['timestamp']))
            # time.append(row['timestamp'])
            
            # Append 'accX', 'accY', 'accZ' as floats
            accel.append([
                float(row['accX']),
                float(row['accY']),
                float(row['accZ'])
            ])
    
    # Convert time and accel to numpy arrays
    time = np.array(time)
    accel = np.array(accel)
    return time, accel

time,accel = read_csv_to_arrays("sample.csv")
gait = skdh.gait.GaitLumbar()
gait_res = gait.predict(time=time, accel=accel, height=1.8)
gait.save_results(gait_res, "gait_results.csv")
```

以上でCSVファイルから歩容解析を確認できました。[GaitLumbar()](https://scikit-digital-health.readthedocs.io/en/latest/ref/generated/skdh.gait.GaitLumbar.html#skdh.gait.GaitLumbar)や[predict()](https://scikit-digital-health.readthedocs.io/en/latest/ref/generated/skdh.gait.GaitLumbar.html#skdh.gait.GaitLumbar.predict)の引数に詳細な設定項目が記載されているので、そちらも一緒に確認しておいくと良いでしょう。





