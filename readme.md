# DC電源電圧電流計 for LeRobot SO-ARM101
## Proto sample picture
<img src="media/IMG_2071.jpg" width="300">

## Function
  - 電源ON/OFF
  - 電圧計測：範囲 DC 4.5 ～ 24.0[V]、精度 0.1[V]（*1）
  - 電流計測：範囲 DC 0.00 ～ 10.00[A]、精度 0.01[A] (*2) 

    *1) Output側のケーブル長により、実際の電源電圧は多少表示値より降下する（ケーブルの抵抗値による電圧降下が発生するため）
    *2) 電圧電流計自身の電源も計測対象の電源より一緒に供給するため、計測した消費電流(表示値)には約20mAのデジタルパネルメータ自身の消費電流を含む

## Part List
| # | Name | cnt | detail | url |
|:-:|:--:|:-----:|:-------:|:--------------------------------:|
| 1 | Voltammeter | 1 | LEDデジタルパネルメーター<br> 電圧・電流同時表示<br> DE-2645-02 [100V・10A] | https://akizukidenshi.com/catalog/g/g109738/ |
| 2 | ロッカーSW | 1 | ロッカースイッチ<br> CW-SB11KKFF | https://akizukidenshi.com/catalog/g/g131326/ |
| 3 | DCジャック（メス） | 1 | 2.1mm標準DCジャック<br> 中継用<br> MJ-077N | https://akizukidenshi.com/catalog/g/g106343/ |
| 4 | DCプラグ（オス） | 1 | 2.1mm標準DCプラグ(4A)<br> 内径2.1mm外径5.5mm<br> MP121CF | https://akizukidenshi.com/catalog/g/g106712/ |
| 5 | DCワイヤ | 1 | VFF/スピーカーコード<br> 0.3sq 5m 赤黒 | https://akizukidenshi.com/catalog/g/g106757/ |
| 6 | M3タッピング | 8(50) | タッピングビス 3×10<br> B1・なべ・2種<br> 1パック50個入り | https://akizukidenshi.com/catalog/g/g110461/ |
| 7 | ゴムブッシュ | 2(50) | uxcell 50個 ラバーグロメット<br> 5mm 内径7mm<br> 電気配線ガスケット 黒 | https://www.amazon.co.jp/dp/B0DB7YD7VR/ |
| 8 | ファストン端子<br>(#187) | オス5、<br>メス7<br>(各30) | 平型圧着端子セット<br> オス・メス3種<br> 180個(各30個)セット | https://www.amazon.co.jp/dp/B0DB7YD7VR/ |
| 9 | 収縮チューブ | 適当 | 熱収縮チューブ<br>(スミチューブC クリア)<br> Φ1.5×0.2×1m | https://akizukidenshi.com/catalog/g/g108635/ |

## 3D printing parts
* x1 [Bottom cover](stl/voltammeter_box_back.stl)
* x1 [Body cover](stl/voltammeter_box_body.stl)
* x1 [Front cover](stl/voltammeter_box_front.stl)

## Wiring
* Schematics  
[![Schematics](media/voltammeter_box.png)](media/voltammeter_box.pdf)  

## Assembling
* Input wire（※）
  * MJ-077N/センター - <VFF/スピーカーコード赤：200mm ～ 適宜 > - ファストン#187メス （ -> CW-SB11KKFF/IN）
  * MJ-077N/外側電極 - <VFF/スピーカーコード黒：200mm ～ 適宜 > - ファストン#187オス （ -> DE-2645-02/3極コネクタ（黒））  

  ※）**注意事項**
    * MJ-077N側はワイヤーをはんだ付けする
    * VFF/スピーカーコード赤側には、収縮チューブをつける
    * VFF/スピーカーコードには、ゴムブッシュをつける
 
* Output wire（※）
  * MP121CF/センター - <VFF/スピーカーコード赤：200mm ～ 適宜 > - ファストン#187メス （ -> Relay wire ファストン#187オス）
  * MP121CF/外側電極 - <VFF/スピーカーコード黒：200mm ～ 適宜 > - ファストン#187メス （ -> DE-2645-02/3極コネクタ（青））  

  ※）**注意事項**
    * MP121CF側はワイヤーをはんだ付けする
    * VFF/スピーカーコード赤側には、収縮チューブをつける
    * VFF/スピーカーコードには、ゴムブッシュをつける

* PWR connector（DE-2645-02付属2極コネクタ）
  * DE-2645-02/2極コネクタ(赤) - ファストン#187オス （ -> Relay wire ファストン#187メス）
  * DE-2645-02/2極コネクタ(黒) - 収縮チューブで、先端を絶縁する（接続なし）
* Meter connector（DE-2645-02付属3極コネクタ）
  * DE-2645-02/3極コネクタ（黒） - ファストン#187メス （ -> MJ-077N/外側電極/ファストン#187オス）
  * DE-2645-02/3極コネクタ（赤） - ファストン#187オス （ -> Relay wire ファストン#187メス）
  * DE-2645-02/3極コネクタ（青） - ファストン#187オス （ -> MP121CF/外側電極/ファストン#187メス）
* Relay wire
  ```mermaid
  graph TD
    subgraph Relay wire
        A[Connector<br> ファストン#187メス] ===== |VFF/スピーカーコード赤※：50mm| B[Connector<br> ファストン#187メス] ==== |VFF/スピーカーコード赤※：50mm| C[Connector<br> ファストン#187メス] ==== |VFF/スピーカーコード赤※：50mm| D[Connector<br> ファストン#187オス]
    end
    A -.- E([CW-SB11KKFF/IN<br>（ファストン#187オス）])
    F([DE-2645-02<br>2極コネクタ（赤）<br>（ファストン#187オス）]) -.- B
    G([DE-2645-02<br>3極コネクタ（赤）<br>（ファストン#187オス）]) -.- C
    H([MP121CF/センター<br>（ファストン#187メス）]) -.- D
  ```
  ※)「VFF/スピーカーコード赤」は、黒ラインを使わず、赤ラインだけにしたものを使う
