
***
# Welcome to the 電腦輔助設計實習(四設二甲) 40223103 李靜如 the homework wiki!

## *期中前
##  到10/20為止的課堂回顧:
一、

1. 分組並且進行對老師帳號的Fork。

2. 建立自己的homework頁面(名稱:[2016fallcadp_hw](https://github.com/40223103/2016fallcadp_hw))。

3. 建立一個io的頁面(名稱:[40223103.github.io](https://github.com/40223103/40223103.github.io))。

4. 組長則還須建立一個組的頁面(名稱:[2016fallcadp_ag1](https://github.com/40223103/2016fallcadp_ag1))。

5. 並且將其他組員的homework頁面納入組裡的頁面分支。

二、利用Solvespace練習繪製零件，需繪製的零件有以下五種零件:

1. [零件繪製(3D)](http://solvespace.com/bracket.pl)

2. [2D零件繪製](http://solvespace.com/2d.pl)

3. [零件組立](http://solvespace.com/box.pl)

4. [使用約束條件繪圖](http://solvespace.com/constraints.pl)(含平面機構模擬與關鍵點座標輸出及驗證)

5. [連桿組立與模擬](http://solvespace.com/linkage.pl)

三、

1. 創立[Onshape](https://cad.onshape.com/documents?column=name&order=asc&viewMode=0&tag=54908fc8e4b03db8d1d05b9b)的帳號(用學校電子信箱)。

2. 利用Onshape重新繪製 二大題 所繪製的零件。

3. 比較這兩個軟體所繪製零件的差異。

## *期末前
### w10的作業
繪製方法：

1.先繪製成所需的連桿圖

2.之後點一下需要繪製圖形的點

3.再來點選上方"Analyze"的選項

4.然後點選Trace Point

5.之後移動所畫的連桿件，其所畫出來的線會連成一個不規則的圈

6.輸出我們所畫的圓的座標，點選"Analyze"後，再按"Stop Tracing"

7.儲存檔案後，就會形成Excel可以開的".csv"檔案了

8.再來開啟剛剛儲存的".csv"檔案，按"插入"，"散佈圖"，"帶有平滑線的XY散佈圖"

9.這樣就完成Excel圖形的畫製了

執行方式的[影片](https://vimeo.com/199813557)

### week11_Solvespace教學_甜甜圈
Solvespace
1.Parts(零件繪製)
範例[檔案](http://solvespace.com/bracket.pl)

An introductory tutorial is available, in which we draw the same part that is shown in the demo video.

This covers most of the basic features of SolveSpace, including sketches, constraints, extrusions, and Boolean operations.

When we first run SolveSpace, we will begin with an empty part. Initially, our view of the part will be oriented onto the XY plane; the label for that plane is displayed at the bottom left of the screen (#XY, in dark grey). The axes are also indicated by the three colored arrows at the bottom left; the X, Y, and Z axes are drawn in red, green, and blue respectively.

When we hover the mouse over any entity, constraint, or other object in the sketch, that object will appear highlighted in yellow. For example, the XY plane, which is drawn as a dashed square, will appear highlighted when we hover the mouse over it. The YZ and ZX planes initially look like dashed lines, because they are being viewed on edge; but they still appear highlighted in yellow when we hold the mouse over them. It is similarly possible to highlight the X, Y, and Z axes (which are drawn as arrows), or the origin (which like all points is drawn as a green square).

將圖檔(甜甜圈)存成html，之後放入倉儲內，再利用GitHub內建的stlviewer功能展示。

甜甜圈的繪製[影片](https://vimeo.com/199663699)

2. Assembly [(零件組立)]
(http://solvespace.com/box.pl)

3. Linkages (fourbar & multilink) (四連桿與多連桿運動模擬)
四連桿:
[多連桿](http://solvespace.com/linkage.pl)

4. Compiled & API (編譯與延伸應用)
使用 Virtualbox 虛擬主機執行 Windows 64 位元與 Ubuntu 64 位元環境中的編譯與延伸應用.

Virtualbox Ubuntu 64位元虛擬[檔案]( http://140.130.17.17/public/Ubuntu/1604_solvespace_final/Ubuntu_160464.vdi) (只有在區網可以下載)

###Week12
老師所提供的Windows 7 64 位元環境專用的可攜 Python3.4 解譯環境與 Leo Editor 5.4 版編輯器[下載](http://service.mde.tw/downloads/Ana3__win7_64_201612.7z)

###week13要做修正的指令
依據[上課筆記](https://github.com/mdecourse/2016fallcadp/wiki/%E4%B8%8A%E8%AA%B2%E7%AD%86%E8%A8%98)
修改上傳的資料
由於在期末老師提醒到我的檔案有這個錯誤未用，所以無法正常更新，因此在晚上後找了個空閒時間先將此錯誤修改好。

我修改的方式是在上傳時，指令為：

1.git add .

2.git commit -m "0112"

3.git rm -f -r plugin/liquid_tags/test_data

4.git commit -m "0112"

5.git push

6.完成上傳

[影片](https://vimeo.com/199626045)
