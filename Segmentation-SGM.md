# Segmentation SGM

<div align="center">
<img src="https://github.com/fixstars/segmentation-sgm/wiki/images/segmentation_sgm.png" width=1024 ><br/>
図1：Segmentation SGMの入力(左)と出力(右)
</div>

## Abstract
Semi-Global Matching(SGM)は，精度と処理時間のバランスに優れたステレオマッチングの手法として広く用いられています．本稿では，SGMのコスト最小化の概念をセグメンテーションに応用した，**Segmentation SGM**について述べます．私たちはSegmentation SGMを組み込みGPU向けに実装・最適化し，Jetson TX2上で40~60FPSの性能を達成しています．

## はじめに
シーン中の障害物の認識およびその距離情報は，自動運転システムやロボティクスなど様々な分野で重要な役割を果たします．ステレオビジョンのシステムでは，左右の画像ペアから**ステレオマッチング**によって視差を計算し，各ピクセルの3次元上の距離を推定することができます．ステレオマッチング手法の中でも**Semi-Global Matching**(SGM)[1]は精度と処理時間のバランスに優れたアルゴリズムとして知られています．私たちは以前，SGMをGPU向けに実装した[libSGM](https://github.com/fixstars/libSGM)を開発しています．

SGMで得られたピクセルレベルの視差情報は，後段の処理でより抽象的な，物体のレベルに変換する必要があります．Daimler社の研究グループは，ピクセルレベルと物体レベルとの間を埋めるシーンの中間表現として**Stixel**[2][3]を提案しています．Stixelは図1(右)のように短冊状のセグメントを単位として物体の要素を表現するもので，ピクセルレベルの視差情報よりもコンパクトであり，かつ物体の要素を表現するのに十分というメリットがあります．

本稿で述べるSegmentation SGMは，図1のように視差画像を入力としてStixelを計算するアルゴリズムです．Daimlerの手法[2][3]を基本的なコンセプトにしつつ，SGMのアルゴリズムを応用して物体のセグメンテーションを実現しました．また，私たちはこのアルゴリズムをGPU向けに実装し，リアルタイム処理も可能にしています．

## Stereo SGM
Segmentation SGMの説明の前に，ステレオマッチングにおけるSemi-Global Matching(Stereo SGM)を説明します．

### ステレオマッチング
左右の画像ペアが与えられたとき，左画像の各画素に対応する画素を，右画像から探す問題を考えます．左右の画像は平行化(Rectification)済みであり，対応点は左右の画像で同じ行<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_0.gif"/>に見つけられるとします．左画像の画素<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_1.gif"/>と右画像の画素<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_2.gif"/>とが対応するとき，この水平方向の差<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_3.gif"/>を視差と呼びます．

Stereo SGMでは，画素<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_4.gif"/>と<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_5.gif"/>個の視差候補<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_6.gif"/>について，対応の妥当性を与えるコスト関数<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_7.gif"/>を定義し，コストが最も小さくなる<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_8.gif"/>を求めることによって視差を推定します．

### Matching Cost
コストのベースとなるのが，画素間の類似度を表すマッチングコストです．Stereo SGMでは，計算量とロバスト性の面からCensus特徴量が有力とされています．Census特徴量は注目画素の輝度値と周辺画素の輝度値を比較し，その大小を1/0のビット列で表現したものです．特徴量間の類似度はビット列のハミング距離によって定義されます．

### Cost Aggregation
コスト最小化にマッチングコストだけを使用すると，テクスチャレスな領域などを十分に識別できず，誤対応を生みやすい問題があります．より正確な結果を得るため，視差の連続性(空間的に滑らかに変化すること)を制約としてコストに取り入れます．

視差の連続性は上下左右に発生しているため，2次元の制約をかけるのが一般的ですが，SGMではこれを**複数の1次元の制約を組み合わせたもの**で近似します．制約を1次元に限定することで，動的計画法(DP)による効率的な最適化が可能になるというメリットが生まれます．

画素<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_9.gif"/>，視差<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_10.gif"/>におけるコストを<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_11.gif"/>とします．<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_12.gif"/>はDPを行う1次元の経路(Path)の方向ベクトルを表します．<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_13.gif"/>は典型的には左右上下と対角方向の計8種類あります．

<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_14.gif"/>は画像の端からスタートし，<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_15.gif"/>方向に沿って漸化式的に計算します．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_0.gif" vspace="20"/></div>

<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_16.gif"/>はマッチングコストを表します．もう一方の<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_17.gif"/>で囲まれた項は，視差の連続性の制約を表します．意味合いとしては，前回アクセスした画素<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_18.gif"/>と現在の画素<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_19.gif"/>の視差の値を比較して，

- **視差の値が同じ<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_20.gif"/>ペナルティなし**
	- これは，物体の表面は局所的に奥行きが一定である，という先見情報に基づいています
- **視差の値が1だけ違う<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_21.gif"/>ペナルティ<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_22.gif"/>を加算**
	- 物体には傾いた平面や曲面など，奥行きが少しずつ変化する部分もあります
	- この場合には<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_23.gif"/>というペナルティ値を足すことにします
- **視差の値が2以上違う<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_24.gif"/>ペナルティ<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_25.gif"/>を加算**
	- 物体境界では奥行きが不連続であり，視差が急激に変化することもあります
	- この不連続性を扱うため，一定以上の違いに対して一律で<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_26.gif"/>というペナルティ値を足します

といった具合に，視差の不連続さに応じて異なるペナルティをかけているということになります．

### Winner-Takes-All
以上のDPを全ての方向について行ったのち，その結果を足し合わせたものを<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_27.gif"/>とします．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_1.gif" vspace="20"/></div>

最後に，各画素<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_28.gif"/>について<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_29.gif"/>が最小となる<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_30.gif"/>を選択することで視差を得ます．この手続きをWinner-Takes-Allと呼びます．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_2.gif" vspace="20"/></div>

## Segmentation SGM
SGMは事前に定義した解集合(視差の候補)の中から最適なものを選ぶという点で，離散最適化問題と考えることができます．視差<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_31.gif"/>のことをより一般的に「ラベル」と呼ぶことにすると，あるラベル<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_32.gif"/>に対応するマッチングコストと，ラベル間の遷移に対するペナルティを適切に定義すれば，SGMは視差計算以外にも応用することができます．Segmentation SGMでは，ラベルを物体(Object)や路面(Ground)に対応させ，コストの最小化によってピクセル単位での分類を実現します．

### データ(視差分布)のモデル
視差画像が与えられ，適当な<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_33.gif"/>について視差画像を垂直方向にスキャンした際の視差分布を考えます．図2はその例です．
<div align="center">
<img src="https://github.com/fixstars/segmentation-sgm/wiki/images/models.png" width=1024><br/>
図2：データ(視差分布)のモデル
</div>

<br/>

<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_34.gif"/>に対する<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_35.gif"/>の変化は，物体上ではほぼ一定，路面上では直線的です．そこで，ある区間で視差値が一定のものを物体(Object)，直線的に変化するものを路面(Ground)とし，視差分布はこれらの組み合わせで構成されているものと考えます．

### ラベルの定義
物体(Object)に対応するラベルを以下のように定義します．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_3.gif" vspace="20"/></div>

<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_36.gif"/>は視差値<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_37.gif"/>を代表値としてもつ物体を表します．

路面(Ground)に対応するラベルを<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_38.gif"/>とします．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_4.gif" vspace="20"/></div>

<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_39.gif"/>に属する視差は<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_40.gif"/>空間上で直線<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_41.gif"/>上に分布しているとします．

これらのラベルを合わせたものが全体のラベル集合です．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_5.gif" vspace="20"/></div>

Segmentation SGMは与えられた視差分布をもとに，各画素を<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_42.gif"/>のいずれかに分類する問題を解きます．

### DP
コストの定義の前に，Segmentation SGMで行われるDPについて触れておきます．

まず入力視差画像を5~10ピクセル程度の幅で水平方向に分割し，分割した各領域に対して水平方向のメディアンフィルタを適用します．これによって水平方向の画像幅の削減，ノイズの除去を行います．ここでは高さ方向への操作は行いません．

その後，図3のように各列に対して上下方向のDPを行います．Stereo SGMと同様に，マッチングコストとラベルの遷移に対するペナルティから構成されるコストを，各画素について計算していきます．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_6.gif" vspace="20"/></div>

<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_43.gif"/>はラベル<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_44.gif"/>に対するマッチングコストを，<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_45.gif"/>はラベルが<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_46.gif"/>に遷移した場合のペナルティを表します．<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_47.gif"/>は画像幅を削減した視差画像上での座標を表します．<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_48.gif"/>はDPの方向ベクトルを表し，上下方向の2種類です．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_7.gif" vspace="20"/></div>

<br/>

<div align="center">
<img src="https://github.com/fixstars/segmentation-sgm/wiki/images/scan.png" width=256><br/>
図3：Segmentation SGMにおけるDP
</div>

<br/>

このDPは水平方向の依存を考慮しないため，各列について並列に計算することができます．上から下方向，下から上方向の2つのDPの結果を足し合わせ，最後にWinner-Takes-Allで最小コストをとるラベルを選択します．

### マッチングコストの定義
Segmentation SGMのDPで使用するマッチングコストを定義します．

#### 物体のマッチングコスト
座標<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_49.gif"/>において視差値<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_50.gif"/>が観測されているとします．このとき物体<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_51.gif"/>のマッチングコストを以下のように定義します．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_8.gif" vspace="20"/></div>

<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_52.gif"/>は視差値<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_53.gif"/>を代表値としてもつことから，<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_54.gif"/>からの距離<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_55.gif"/>をコストとします．

#### 路面のマッチングコスト
次に，路面<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_56.gif"/>のマッチングコストを以下のように定義します．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_9.gif" vspace="20"/></div>

<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_57.gif"/>は路面モデルにおいて期待される視差値<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_58.gif"/>であり，垂直位置<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_59.gif"/>の1次関数で与えられます．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_10.gif" vspace="20"/></div>

パラメータ<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_60.gif"/>は，理論的にはカメラの高さと傾きから計算できますが，観測した視差値から推定することも可能です．路面に属する視差は<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_61.gif"/>空間上で直線上に分布しているため，RANSACやHough変換などを用いて<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_62.gif"/>を推定できます．

ちなみに，<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_63.gif"/>となるような<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_64.gif"/>が画像の範囲内(<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_65.gif"/>)に存在する可能性があります．これは水平線に対応しており，これより上部(<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_66.gif"/>)に路面は存在し得ないため，<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_67.gif"/>を割り当てないよう考慮が必要です．

### 遷移ペナルティの定義
ラベルの遷移ペナルティを定義します．DPの方向として上から下，<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_68.gif"/>の順にスキャンする場合を考えます．前回アクセスした画素<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_69.gif"/>と現在の画素<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_70.gif"/>のラベルの遷移の仕方は大きく分類すると，以下の4種類になります．

- <img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_71.gif"/> (物体から物体)
- <img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_72.gif"/> (物体から路面)
- <img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_73.gif"/> (路面から物体)
- <img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_74.gif"/> (路面から路面)

次に各遷移についてペナルティを定義していきます．
<div align="center">
<img src="https://github.com/fixstars/segmentation-sgm/wiki/images/transition_model.png" width=640><br/>
図4：ラベル間の遷移
</div>

#### <img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_75.gif"/>の遷移
遷移前のラベルを<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_76.gif"/>，遷移後のラベルを<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_77.gif"/>とし，<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_78.gif"/>の遷移ペナルティを以下のように定義します．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_11.gif" vspace="20"/></div>

ラベルが変化しない場合にコスト0とします．ポイントは<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_79.gif"/>と<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_80.gif"/>の場合です．

<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_81.gif"/>の場合を考えます．ラベルはその物体の代表視差値を表すので，遷移前の<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_82.gif"/>が奥側(視差小)，遷移後の<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_83.gif"/>が手前側(視差大)という関係性になります(図4左)．路面に直立する物体が前後に並ぶとこのような関係性になります．

<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_84.gif"/>の場合，遷移前の<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_85.gif"/>が手前側(視差大)，遷移後の<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_86.gif"/>が奥側(視差小)という関係性になります(図4中)．これは遷移前の物体が浮いていることになり，実際のシーンであまり起こらないと考えられます．※支柱によって支えられている道路標識などはこちらのパターンに当てはまることがあります．

以上を考慮し，Segmentation SGMでは<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_87.gif"/>となるようにペナルティを設定しています．

#### <img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_88.gif"/>の遷移
<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_89.gif"/>の遷移ペナルティを以下のように定義します．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_12.gif" vspace="20"/></div>

物体から路面への遷移は物体の底部で発生し，その前後で視差値は共有されています(図4右)．従って，上式のとおり<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_90.gif"/>の場合のみ<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_91.gif"/>，それ以外は<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_92.gif"/>(この遷移は許可しない)とします．

#### <img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_93.gif"/>の遷移
<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_94.gif"/>の遷移ペナルティを以下のように定義します．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_13.gif" vspace="20"/></div>

路面から物体への遷移を表しますが，遷移の直後は物体の上部を指していることになります．ここでは，少なくとも物体が手前側，<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_95.gif"/>であることが想定されます(図4右)．<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_96.gif"/>の場合，物体は地面に沈んでいることになり，ほぼ起こり得ないと考えられます．従って，上式のとおり<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_97.gif"/>の場合のみ<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_98.gif"/>，それ以外は<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_99.gif"/>とします．

#### <img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_100.gif"/>の遷移
<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_101.gif"/>の遷移ペナルティを以下のように定義します．

<div align="center"><img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/equation_14.gif" vspace="20"/></div>

<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_102.gif"/>と同様に，ラベルが変化しない場合にコスト0とします．

#### 逆方向のスキャン
ここまで，上から下にスキャンする場合の遷移ペナルティを定義しました．逆方向にスキャンする場合も，同様のやり方でペナルティを定義します．

### Region Merging
上下方向のDPの結果を足し合わせ，Winner-Takes-Allで各画素ごとに最小コストをとるラベルを選択します．後処理として，各列について同一ラベルが連続している領域を統合していき，1つのセグメントとして出力します．物体(<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_103.gif"/>)に属するセグメントを抽出し，その視差値の大小でカラー描画した結果を図5に示します．

<div align="center">
<img src="https://github.com/fixstars/segmentation-sgm/wiki/images/region_merging.png" width=1024><br/>
図5：Region Mergingの結果の例
</div>

## GPUへの実装
私たちはSegmentation SGMを組み込みGPU向けに実装・最適化しました．Segmentation SGMの計算量は大よそ画像幅<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_104.gif"/>画像高さ<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_105.gif"/>視差サイズに比例したものとなります.
高さ方向はDPの依存性のため並列化できませんが，幅方向は依存性が無いため容易に並列化可能です．視差(ラベル)方向のループもWarp Shuffleを利用して効率的に実装しています．

私たちが以前に実装したStereo SGM(libSGM)とSegmentation SGMを組み合わせたシステムにおいて，Jetson TX2上で処理時間を計測した結果を以下の表に示します．

|Width x Height x Max Disparity|<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_106.gif"/>|<img src="https://github.com/fixstars/segmentation-sgm/wiki/formulas/inline_107.gif"/>|
|--|--|--|
|Stereo SGM (libSGM) |30 [ms] (33FPS) |50[ms] (20FPS) |
|Segmentation SGM    |16 [ms] (64FPS) |23[ms] (44FPS) |
|Total               |46 [ms] (22FPS) |73[ms] (14FPS) |

Segmentation SGM単体では40～60FPSを達成しており，Stereo SGMと組み合わせて10～20FPSを達成しています．最新のJetson AGX Xavierでは未評価ですが，CUDAコア数がTX2の2倍あることから，さらなる性能向上が期待できるでしょう．

## 参考文献
[1] H. Hirschmuller, "Accurate and Efficient Stereo Processing by Semi-Global Matching and Mutual Information, " Proc. IEEE Conf. Computer Vision and Pattern Recognition, vol. 2, pp. 807-814, June 2005.

[2] D. Pfeiffer, U. Franke, Towards a global optimal multi-layer Stixel representation of dense 3D data, in: British Machine Vision Conference, 2011.

[3] D. Pfeiffer, The Stixel world - a compact Medium-level representation for efficiently modeling dynamic three-dimensional environments, Ph.D. thesis, Humboldt-Universit¨at zu Berlin (2011).
