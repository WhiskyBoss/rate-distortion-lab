# 率失真理論實驗室 Rate–Distortion Lab

Shannon 率失真理論的互動教學網站，單一自包含 `index.html`，零外部相依。

## 功能
- Bernoulli R(D)=H(p)−H(D) 與 Gaussian R(D)=½·log₂(σ²/D) 曲線疊圖、工作點與切線斜率 λ
- 反函數 D(R)（Bernoulli 以二分法求解）、斜率公式與數值微分一致
- 最佳測試通道：Bernoulli 反向通道 X=X̂⊕Z（q=(p−D)/(1−2D)，前向通道由 Bayes 導出，I(X;X̂)=R(D) 驗證）；Gaussian X=X̂+Z 分解與 6 dB/bit
- Blahut–Arimoto 迭代：斜率 s 參數化求一般離散信源（二元/三元/四元、Hamming 失真）的 R(D) 點與 q(x̂|x)，與 Bernoulli 閉合解對照
- 反向注水（reverse water-filling）：平行 Gaussian 分量位元分配、水位 θ 二分求解、啟用/放棄分量視覺化、與平均分配對照；亦支援失真目標版
- 頻譜預設（範例）與自訂變異數輸入

## 免責聲明
非營利教育用途之教學模型，所有運算皆在瀏覽器本機執行，不蒐集任何資料。R(D) 為 Shannon 理論漸近下限，實際編碼器效能受區塊長度與實作影響；頻譜預設為範例資料。作者不對使用本頁造成的任何損失負責。
