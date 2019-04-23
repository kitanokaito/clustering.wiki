## 研究１
## コンパイルメモ

### 人工データ
HCM

<pre>g++ -o hcm -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 hcm.cxx matrix.cxx vector.cxx hcm_main_2d-Gaussian-2clusters.cxx</pre> 



SFCMA
正解の帰属度
<pre>g++ -o sfcma_E1.00001 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx hcm.cxx matrix.cxx vector.cxx sfcma_main_2d-Gaussian-2clusters.cxx</pre>

クラスタ中心の真値
<pre>g++ -o sfcma_E1.00001 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx hcm.cxx matrix.cxx vector.cxx sinti_sfcma_main_2d-Gaussian-2clusters.cxx</pre>

<pre>./sfcma_E1.00001</pre>

正解の帰属度
<pre>g++ -o sfcma_E2 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx hcm.cxx matrix.cxx vector.cxx sfcma_main_2d-Gaussian-2clusters.cxx</pre>

クラスタ中心の真値
<pre>g++ -o sfcma_E2 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx hcm.cxx matrix.cxx vector.cxx sinti_sfcma_main_2d-Gaussian-2clusters.cxx</pre>

<pre>./sfcma_E2</pre>

EFCMA
正解の帰属度
<pre>g++ -o efcma_E2 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 efcm.cxx efcma.cxx hcm.cxx matrix.cxx vector.cxx efcma_main_2d-Gaussian-2clusters.cxx</pre>

クラスタ中心の真値
<pre>g++ -o efcma_E2 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 efcm.cxx efcma.cxx hcm.cxx matrix.cxx vector.cxx sinti_efcma_main_2d-Gaussian-2clusters.cxx</pre>

<pre>./efcma_E2</pre>

正解の帰属度
<pre>g++ -o efcma_E100000 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 efcm.cxx efcma.cxx hcm.cxx matrix.cxx vector.cxx efcma_main_2d-Gaussian-2clusters.cxx</pre>

クラスタ中心の真値
<pre>g++ -o efcma_E100000 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 efcm.cxx efcma.cxx hcm.cxx matrix.cxx vector.cxx sinti_efcma_main_2d-Gaussian-2clusters.cxx</pre>

<pre>./efcma_E100000</pre>

QFCMA
正解の帰属度
<pre>g++ -o qfcma_E2_L2 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx efcm.cxx efcma.cxx qfcma.cxx hcm.cxx matrix.cxx vector.cxx qfcma_main_2d-Gaussian-2clusters.cxx</pre>

クラスタ中心の真値
<pre>g++ -o qfcma_E2_L2 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx efcm.cxx efcma.cxx qfcma.cxx hcm.cxx matrix.cxx vector.cxx sinti_qfcma_main_2d-Gaussian-2clusters.cxx</pre>

<pre>./qfcma_E2_L2</pre>

正解の帰属度
<pre>g++ -o qfcma_E2_L100000 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx efcm.cxx efcma.cxx qfcma.cxx hcm.cxx matrix.cxx vector.cxx qfcma_main_2d-Gaussian-2clusters.cxx</pre>

クラスタ中心の真値
<pre>g++ -o qfcma_E2_L100000 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx efcm.cxx efcma.cxx qfcma.cxx hcm.cxx matrix.cxx vector.cxx sinti_qfcma_main_2d-Gaussian-2clusters.cxx</pre>

<pre>./qfcma_E2_L100000</pre>

正解の帰属度
<pre>g++ -o qfcma_E1.01_L2 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx efcm.cxx efcma.cxx qfcma.cxx hcm.cxx matrix.cxx vector.cxx qfcma_main_2d-Gaussian-2clusters.cxx</pre>

クラスタ中心の真値
<pre>g++ -o qfcma_E1.01_L2 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx efcm.cxx efcma.cxx qfcma.cxx hcm.cxx matrix.cxx vector.cxx sinti_qfcma_main_2d-Gaussian-2clusters.cxx</pre>

<pre>./qfcma_E1.01_L2</pre>

正解の帰属度
<pre>g++ -o qfcma_E1.01_L100000 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx efcm.cxx efcma.cxx qfcma.cxx hcm.cxx matrix.cxx vector.cxx qfcma_main_2d-Gaussian-2clusters.cxx</pre>

クラスタ中心の真値
<pre>g++ -o qfcma_E1.01_L100000 -DCLASSIFICATION_FUNCTION -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx efcm.cxx efcma.cxx qfcma.cxx hcm.cxx matrix.cxx vector.cxx sinti_qfcma_main_2d-Gaussian-2clusters.cxx</pre>

<pre>./qfcma_E1.01_L2</pre>

### 実データ

SFCMA

Em 5.00から0.05刻みで1.01まで
<pre>g++ -o sfcma_seeds_5.00_0.05_1.01 -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx hcm.cxx matrix.cxx vector.cxx sfcma_main_seeds_dataset.cxx</pre>

csv出力
<pre>./sfcma_seeds_5.00_0.05_1.01 -> 5.00_0.05_1.01.csv</pre>

EFCMA

lm 0.01から0.01刻みで1まで
<pre>g++ -o efcma_seeds_0.01_1 -DCHECK_ANSWER -std=c++11 efcm.cxx efcma.cxx hcm.cxx matrix.cxx vector.cxx efcma_main_seeds_dataset.cxx</pre>

csv出力
<pre>./efcma_seeds_0.01_1 -> 0.01_1.csv</pre>

QFCMA

Em 5.0から1.05まで lm 0.01から0.8まで
<pre>g++ -o qfcma_seeds_5.0-1.05_0.01-0.8 -DCHECK_ANSWER -std=c++11 sfcm.cxx sfcma.cxx efcm.cxx efcma.cxx qfcma.cxx hcm.cxx matrix.cxx vector.cxx qfcma_main_seeds_dataset.cxx</pre>

csv出力
<pre>./qfcma_seeds_5.0-1.05_0.01-0.8</pre>

### スパース

HCM
<pre>g++ -DCHECK_ANSWER -std=c++11 vector.cxx matrix.cxx sparseVector.cxx sparseMatrix.cxx sparseHcm.cxx hcm_main_2d-Gaussian-2clusters-sparse1002.cxx </pre>
<pre></pre>
SFCMA
<pre>g++ -DCHECK_ANSWER -std=c++11 vector.cxx matrix.cxx sparseVector.cxx sparseMatrix.cxx sparseHcm.cxx sfcm.cxx sfcma.cxx sparse_sfcma_main_2d-Gaussian-2clusters.cxx</pre>
<pre></pre>
EFCMA
<pre>g++ -DCHECK_ANSWER -std=c++11 vector.cxx matrix.cxx sparseVector.cxx sparseMatrix.cxx sparseHcm.cxx efcm.cxx efcma.cxx sparse_efcma_main_2d-Gaussian-2clusters.cxx</pre>
<pre></pre>
QFCMA
<pre>g++ -DCHECK_ANSWER -std=c++11 vector.cxx matrix.cxx sparseVector.cxx sparseMatrix.cxx sparseHcm.cxx sfcm.cxx sfcma.cxx efcm.cxx efcma.cxx qfcma.cxx sparse_qfcma_main_2d-Gaussian-2clusters.cxx</pre>
<pre></pre>


