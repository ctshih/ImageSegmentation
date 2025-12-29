# ImageSegmentation
3D AmiraMesh 影像分群與去雜訊工具

## 1. 程式目的
ImageSegmentation 用於處理 3D AmiraMesh 影像，依「連通性（connectivity）」將影像中的 voxel 分群，使每一群 voxel 皆為彼此連通的區塊（segment）。

主要用途包括：
- 去除背景與亮度雜訊
- 將彼此黏連的結構切開
- 將大型 3D 影像分割為多個獨立 AmiraMesh 檔案
- 作為 FAST tracing 的前處理步驟

## 2. 基本概念
### 2.1 連通分群
在 3D 影像中，只要 voxel 彼此相鄰且未被歸零，即視為連通，會被歸為同一個 segment。

### 2.2 亮度門檻
低於指定亮度門檻的 voxel 會被視為背景並歸零，用以移除雜訊與切斷非預期連結。

### 2.3 區塊大小門檻
依 segment 內 voxel 數量設定下限，小於門檻的區塊會被視為雜訊並捨棄。

## 3. 執行環境與必要檔案
- Windows 執行檔：ImageSegmentation_IT_W64.exe
- Linux 執行檔：ImageSegmentation_IT_Linux.exe
- 設定檔：*.in
- 輸入影像：AmiraMesh 3D volume data (*.am)

注意事項：
- .in 檔內 YES / NO 必須全大寫
- 輸出檔案會產生在輸入影像所在資料夾

## 4. .in 設定檔範例說明
### 4.1 必要參數（請依需求自行調整其值）
- `Image_File_Name` 路徑與檔名
- `Segment_Size_Threshold` 區塊大小門檻：連結畫素數少於此值者，該區塊不會輸出
```
Image_File_Name = path/to/image.am
Segment_Size_Threshold = 500
```

### 4.2 選用參數
- `Intensity_Threshold` 亮度門檻：intensity 低於此值的點 intensity 會被歸零
- `Calculate_Surface_Area` 是否計算表面積（該區塊「非內部」之畫素數）
- `Output_Info_Only`：只輸出各區塊統計資料，不輸出對應的 AmiraMesh 檔
- `Change_Bounding_Box`：是否依照每個區塊的實際範圍重新設定 bounding box，以節省 AmiraMesh 檔容量
- `Output_Boundary_Field`：除了各區塊 intensity 的 am 檔以外，另外輸出紀錄 boundary field（每個點離區塊邊界的最短距離）的 am 檔
- `Save_Available_Segments_Into_One_File`：不將各個區塊分開輸出 am 檔，而是所有區塊都放在同一個 am 檔中

```
Intensity_Threshold=250
Calculate_Surface_Area=NO
Output_Info_Only=NO
Change_Bounding_Box=YES
Output_Boundary_Field=NO
Save_Available_Segments_Into_One_File=NO
```

## 5. 執行方式
單一檔案：
1. 準備 .in 設定檔
2. 將 .in 拖曳到 ImageSegmentation_IT_W64.exe
3. 至輸入影像資料夾檢查輸出結果

批次處理：
可透過 .bat 腳本呼叫多個 .in 檔進行批次分割

## 6. AmiraMesh 座標與 Bounding Box
- define Lattice X Y Z 為 voxel 格點數
- BoundingBox 為真實空間座標範圍
- voxel 儲存順序為 X → Y → Z
- 是否調整 bounding box 建議在 segmentation 階段即決定

## 7. 常見問題
- 全部接成一大塊：`Intensity_Threshold` 過低，可調高看看
- 顯然是雜訊的小區塊一大堆：`Segment_Size_Threshold` 過低，可調高看看
- 參數設定無效：確認 YES / NO 為全大寫
- 輸出檔案過多：先使用 `Output_Info_Only` 測試
