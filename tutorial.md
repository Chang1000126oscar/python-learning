# Python 從零到進階：全中文教學

2026-11-27

## 開始之前

這份教學全部用中文解釋。程式碼裡的英文單字當作「指令代號」來記就好，不需要看懂英文句子。第 1～11 章是基礎，第 12～13 章是進階，每章最後都有練習題，答案在附錄。

**讀法：**

1. 每個範例都自己打一遍，不要複製貼上，手打才記得住。
2. 打完馬上執行，對照說明看結果有沒有一樣。
3. 動手改改看：把數字或文字換掉，看會發生什麼事。
4. 練習題做完再進下一章。

### 安裝 Python（Windows）

1. 打開 Microsoft Store，搜尋「Python Install Manager」並安裝。這是 Python 官方現在推薦的安裝方式，它會幫你裝好最新版的 Python 3（[python.org](https://www.python.org/downloads/latest/pymanager/)）。
2. 開始選單搜尋「cmd」，打開「命令提示字元」。
3. 輸入 `python --version` 再按 Enter，出現 `Python 3.x.x` 就代表裝好了。
4. 第一次執行如果跳出要你回答 Y/N 的英文問題，按 `Y` 再按 Enter 就可以。

### 安裝 VS Code（寫程式的軟體）

1. 到 code.visualstudio.com 下載並安裝 VS Code。
2. 打開 VS Code，點左邊工具列的「方塊」圖示（擴充功能），搜尋 `Chinese (Traditional)`，安裝微軟出的繁體中文語言包，重新啟動後介面就會變中文。
3. 一樣在擴充功能裡搜尋 `Python`，安裝微軟出的 Python 擴充功能。

### 怎麼執行程式

1. 在桌面建一個資料夾，例如 `python練習`。
2. VS Code 點「檔案 → 開啟資料夾」，選這個資料夾。
3. 新增檔案，檔名用英文或數字，結尾一定要是 `.py`，例如 `ch1.py`。
4. 寫好程式後按右上角的 ▷（執行）按鈕，結果會顯示在下方的「終端機」。

檔案名稱建議用英文和數字（例如 `ch1.py`），因為有些工具遇到中文檔名會出錯；檔案**裡面**的程式碼則可以放中文。

## 第 1 章 第一個程式

`print` 的意思是「印出」，括號裡放什麼，它就把什麼顯示在螢幕上。

```python
print("你好，世界")
print("我在學 Python")
print(123)
print(1 + 2)
print("1 + 2")
```

執行結果：

```
你好，世界
我在學 Python
123
3
1 + 2
```

- **有引號 `" "` = 文字**：原封不動印出來，所以 `"1 + 2"` 印出 `1 + 2`。
- **沒有引號 = 數字或算式**：會先算好再印，所以 `1 + 2` 印出 `3`。
- 程式從上往下一行一行執行，跟 PLC 的階梯圖一樣。

### 註解

`#` 後面的東西叫註解，電腦會直接跳過，是寫給人看的說明。

```python
# 這行是註解，不會執行
print("這行會執行")  # 行尾也可以加註解
```

### 最常見的錯：全形符號

程式裡的括號、引號、逗號、冒號**一定要用半形**（切到英文輸入法再打）。中文輸入法打出的 `（` `）` `“` `”` `，` `：` 是全形，會直接報錯。引號**裡面**的文字才可以用中文和全形標點。

```python
print("哈囉，你好")   # 正確：括號和引號是半形，裡面的逗號是全形沒關係
print（"哈囉"）     # 錯誤：括號是全形
```

### 練習

1. 寫一個程式，分三行印出你的名字、學校、科別。
2. 先用想的：`print("3 * 4")` 和 `print(3 * 4)` 各會印出什麼？再執行確認。（`*` 是乘號）
3. 找錯：`print("今天天氣很好)` 哪裡錯了？

## 第 2 章 變數與資料型別

變數就是「貼了名字的盒子」，用來存資料。`=` 在程式裡的意思是「把右邊放進左邊」，不是數學的等於。

```python
電壓 = 110
電流 = 2.5
名字 = "Chang"
開關 = True

print(電壓)        # 110
print(名字)        # Chang

電壓 = 220        # 盒子裡的東西可以換
print(電壓)        # 220
```

Python 允許中文變數名，剛開始可以先用中文。熟了之後建議改用簡單英文（例如 `voltage`、`led_count`），因為網路上的範例和之後學的 C++ 都是這樣寫。

### 四種基本型別

| 型別代號 | 中文 | 例子 | 說明 |
| --- | --- | --- | --- |
| `int` | 整數 | `110`、`-5`、`0` | 沒有小數點的數字 |
| `float` | 小數（浮點數） | `2.5`、`3.0` | 有小數點的數字 |
| `str` | 字串（文字） | `"Chang"`、`"110"` | 用引號包起來的都是文字，就算裡面是數字 |
| `bool` | 布林（對或錯） | `True`、`False` | 對應邏輯的 1 和 0；第一個字母要大寫 |

用 `type()` 可以查一個東西是什麼型別：`print(type(電壓))` 會印出 `<class 'int'>`。

### 取名規則

- 不能用數字開頭：`1號燈` 不行，`燈_1` 可以。
- 不能有空格，要分開就用底線 `_`：`led_count`。
- 大小寫不同：`Name` 和 `name` 是兩個不同的變數。
- 不能跟關鍵字同名，例如不能叫 `if` 或 `for`。

### 型別轉換

文字和數字不能直接混在一起算，要先轉換：`int()` 轉整數、`float()` 轉小數、`str()` 轉文字。

```python
a = "10"
b = "20"
print(a + b)              # 1020 ← 文字相加是「接在一起」
print(int(a) + int(b))    # 30   ← 轉成整數才是真的加法

print("電壓：" + str(110))  # 電壓：110
print("電壓：" + 110)       # 錯誤 TypeError：文字不能加數字
```

### 練習

1. 建立變數 `寬 = 20`、`高 = 15`，印出面積。
2. `x = "5"`，那 `print(x * 3)` 會印出什麼？先猜再執行。
3. 把文字 `"3.7"` 轉成小數，加上 `1.3` 後印出來。

## 第 3 章 運算

運算分三種：算數字的「算術」、比大小的「比較」、組合條件的「邏輯」。比較和邏輯算出來的結果都是 `True` 或 `False`。

### 算術運算

| 符號 | 意思 | 例子 | 結果 |
| --- | --- | --- | --- |
| `+` | 加 | `7 + 2` | `9` |
| `-` | 減 | `7 - 2` | `5` |
| `*` | 乘 | `7 * 2` | `14` |
| `/` | 除（結果一定是小數） | `7 / 2` | `3.5` |
| `//` | 整數除法（只留商） | `7 // 2` | `3` |
| `%` | 取餘數 | `7 % 2` | `1` |
| `**` | 次方 | `2 ** 3` | `8` |

順序跟數學一樣：先次方、再乘除、後加減，括號最優先。

```python
電壓 = 12
電阻 = 4
電流 = 電壓 / 電阻
功率 = 電壓 * 電流
print(電流)    # 3.0
print(功率)    # 36.0
```

`%` 很常用來判斷奇偶數：`數字 % 2` 等於 0 就是偶數。

### 比較運算

| 符號 | 意思 |
| --- | --- |
| `==` | 等於（兩個等號！一個等號是「放進去」） |
| `!=` | 不等於 |
| `>` / `<` | 大於 / 小於 |
| `>=` / `<=` | 大於等於 / 小於等於 |

```python
溫度 = 35
print(溫度 > 30)     # True
print(溫度 == 25)    # False
```

### 邏輯運算（就是邏輯閘）

| Python | 邏輯閘 | 什麼時候是 True |
| --- | --- | --- |
| `and` | AND 閘 | 兩邊**都是** True |
| `or` | OR 閘 | 兩邊**有一個** True 就行 |
| `not` | NOT 閘 | 把 True 變 False，False 變 True |

```python
門有關 = True
按下啟動 = True
緊急停止 = False

可以運轉 = 門有關 and 按下啟動 and not 緊急停止
print(可以運轉)    # True
```

這段跟你接的電路一樣：門的極限開關和啟動按鈕串聯（AND），緊急停止用常閉接點（NOT）。

### 練習

1. 用 `//` 和 `%` 算出 135 分鐘是幾小時幾分鐘。
2. 一顆 LED 要 20 mA，電源 5 V，LED 壓降 2 V。用程式算出限流電阻要多少 Ω（R = (5 − 2) ÷ 0.02）。
3. 設 `A = True`、`B = False`，先猜 `A and B`、`A or B`、`not (A and B)` 的結果再執行。

## 第 4 章 輸入與輸出

`input` 的意思是「輸入」：程式會停下來等你打字，按 Enter 後把你打的東西交給變數。

```python
名字 = input("請輸入你的名字：")
print("你好，" + 名字)
```

### 重點：input 拿到的一定是文字

就算你打的是 `25`，`input` 給你的也是文字 `"25"`。要拿來計算，就要用第 2 章的 `int()` 或 `float()` 轉換。

```python
數量 = int(input("要印幾個？"))
單價 = float(input("一個多少錢？"))
print(數量 * 單價)
```

### f-string：把變數塞進文字裡

在引號前面加一個 `f`，文字裡用 `{ }` 包住變數，就會自動換成變數的值。不用自己轉 `str()`，是最常用的印法。

```python
電壓 = 12
電流 = 0.75
print(f"電壓 {電壓} V，電流 {電流} A，功率 {電壓 * 電流} W")
# 電壓 12 V，電流 0.75 A，功率 9.0 W
```

控制小數位數：在變數後面加 `:.2f`，意思是「小數點後 2 位」（會四捨五入）。

```python
平均 = 10 / 3
print(f"平均 {平均:.2f}")    # 平均 3.33
```

### 練習

1. 讓使用者輸入兩個整數，印出「A + B = 結果」。
2. 輸入攝氏溫度，換算成華氏（F = C × 9 ÷ 5 + 32），印到小數第 1 位。
3. 為什麼 `x = input("數字：")` 接著 `print(x + 1)` 會出錯？要怎麼改？

## 第 5 章 條件判斷

`if` = 如果、`elif` = 否則如果、`else` = 否則。程式會由上往下檢查條件，**第一個成立的執行，其他的全部跳過**。

```python
溫度 = int(input("現在溫度："))

if 溫度 >= 30:
    print("開冷氣")
elif 溫度 >= 20:
    print("開電風扇")
else:
    print("什麼都不用開")

print("判斷結束")
```

輸入 35 印出「開冷氣」；輸入 25 印出「開電風扇」；輸入 15 印出「什麼都不用開」。不管哪種，最後都會印「判斷結束」。

### 縮排規則（最重要）

- 條件後面一定要加半形冒號 `:`。
- 下一行要縮排 4 個空格（按一下 Tab，VS Code 會自動變成 4 格）。
- **有縮排的行才屬於這個 if**；縮排退回來，就回到外面。Python 用縮排分區塊，C++ 則是用 `{ }`。
- `elif` 可以有很多個，`elif` 和 `else` 也都可以不寫。

### 組合條件

搭配第 3 章的 `and` / `or` / `not`：

```python
天黑 = True
有人經過 = False

if 天黑 and 有人經過:
    print("開燈")
else:
    print("關燈")
```

if 裡面還可以再放 if（嵌套），每多一層就多縮 4 格：

```python
if 天黑:
    if 有人經過:
        print("全亮")
    else:
        print("半亮")
```

### 常見錯誤

- 忘記冒號 → `SyntaxError`。
- 縮排不對齊（有的 3 格有的 4 格）→ `IndentationError`。
- 把 `==` 寫成 `=`：`if 溫度 = 30:` 會報錯，比較要用兩個等號。

### 練習

1. 輸入分數：90 以上印 A、80～89 印 B、70～79 印 C，其他印「要加油」。
2. 輸入一個整數，判斷是奇數還是偶數。
3. （挑戰）輸入年份，判斷是不是閏年。規則：能被 4 整除但不能被 100 整除，或者能被 400 整除。

## 第 6 章 迴圈

迴圈就是「重複做」。`for` 用在知道要做幾次的時候，`while` 用在「條件成立就一直做」的時候。跟 if 一樣，後面要加冒號，重複的內容要縮排。

### for + range

```python
for i in range(5):
    print(i)
```

會印出 0、1、2、3、4（共 5 次）。`i` 是計數用的變數，每跑一圈自動換成下一個數。

| 寫法 | 產生的數字 | 說明 |
| --- | --- | --- |
| `range(5)` | 0, 1, 2, 3, 4 | 從 0 開始，**不包含** 5 |
| `range(1, 6)` | 1, 2, 3, 4, 5 | 從 1 到 5 |
| `range(0, 10, 2)` | 0, 2, 4, 6, 8 | 每次跳 2 |
| `range(5, 0, -1)` | 5, 4, 3, 2, 1 | 倒著數 |

`for` 也可以一個一個拿出文字裡的字：`for 字 in "Python":` 會依序拿到 P、y、t、h、o、n。

### 累加

```python
總和 = 0
for i in range(1, 101):
    總和 += i        # 就是 總和 = 總和 + i
print(總和)          # 5050
```

`+=` 是縮寫，同樣的還有 `-=`、`*=`、`/=`。

### while

```python
倒數 = 5
while 倒數 > 0:
    print(倒數)
    倒數 -= 1
print("發射！")
```

注意：迴圈裡如果忘記改變條件（這裡是 `倒數 -= 1`），就會變成停不下來的無窮迴圈。卡住時在終端機按 `Ctrl + C` 強制停止。

`while True:` 是故意做的無窮迴圈，跟 Arduino 的 `loop()` 一樣，會一直重複，要靠 `break` 跳出來。

### break 和 continue

- `break` = 馬上跳出整個迴圈。
- `continue` = 這一圈剩下的不做了，直接進下一圈。

```python
while True:
    密碼 = input("請輸入密碼：")
    if 密碼 == "1234":
        print("登入成功")
        break
    print("密碼錯誤，再試一次")
```

```python
for i in range(1, 11):
    if i % 3 == 0:
        continue      # 3、6、9 會被跳過
    print(i)
```

### 練習

1. 印出 1 到 10 每個數的平方。
2. 用兩層 `for` 印出九九乘法表（例如 `2 x 3 = 6`）。
3. 猜數字：程式裡先設好答案 `答案 = 37`，讓使用者一直猜，提示「太大」或「太小」，猜中就結束，並印出一共猜了幾次。

## 第 7 章 串列與字典

一個變數只能存一個東西；要存一整組資料，就用串列（list）或字典（dict）。

| 名稱 | 寫法 | 怎麼找資料 | 能不能改 |
| --- | --- | --- | --- |
| 串列 `list` | `[1, 2, 3]` | 用編號（從 0 開始） | 可以 |
| 字典 `dict` | `{"PLA": 0.8}` | 用名稱（鍵） | 可以 |
| 元組 `tuple` | `(10, 20)` | 用編號 | 不行，建好就固定 |

### 串列 list

```python
零件 = ["電阻", "電容", "LED", "繼電器"]

print(零件[0])      # 電阻    ← 第一個的編號是 0
print(零件[-1])     # 繼電器  ← -1 是最後一個
print(零件[0:2])    # ['電阻', '電容']  ← 編號 0 到 1，不含 2
print(len(零件))    # 4       ← len = 長度，有幾個

零件.append("ESP32")   # 加到最後面
零件[1] = "電感"       # 把編號 1 換掉
零件.remove("LED")     # 刪掉 LED

for 項目 in 零件:
    print(項目)
```

編號從 0 開始，就像 PLC 的輸入點從 X0 開始算。

| 常用動作 | 意思 |
| --- | --- |
| `串列.append(x)` | 把 x 加到最後 |
| `串列.insert(i, x)` | 把 x 插到編號 i 的位置 |
| `串列.remove(x)` | 刪掉第一個 x |
| `串列.pop()` | 拿出並刪掉最後一個 |
| `串列.sort()` | 由小到大排序 |
| `x in 串列` | x 在不在裡面（True / False） |
| `len()`、`max()`、`min()`、`sum()` | 個數、最大、最小、總和 |

```python
溫度紀錄 = [28, 31, 29, 35, 30]
平均 = sum(溫度紀錄) / len(溫度紀錄)
print(f"最高 {max(溫度紀錄)}，最低 {min(溫度紀錄)}，平均 {平均:.1f}")
```

### 字典 dict

字典是「名稱 → 資料」的對照表，就像真的字典用字查解釋。冒號左邊叫「鍵」（key），右邊叫「值」（value）。

```python
# 每公克價格（範例數字）
價目表 = {"PLA": 0.8, "PETG": 1.0, "TPU": 1.5}

print(價目表["PLA"])        # 0.8
價目表["ABS"] = 1.2        # 新增（或修改）

if "TPU" in 價目表:
    print("有 TPU")

for 材料, 價格 in 價目表.items():
    print(f"{材料}：每克 {價格} 元")
```

用不存在的鍵去查（例如 `價目表["木頭"]`）會出現 `KeyError`。不確定有沒有時，先用 `in` 檢查。

### 練習

1. 建一個放 5 個同學名字的串列，用 `for` 印出帶編號的名單（`1. 小明`、`2. 小華`…）。
2. 讓使用者輸入 5 個數字存進串列，印出最大、最小、平均。
3. 用字典做一個關鍵字小字典（例如 `{"if": "如果", "for": "重複"}`），讓使用者輸入英文，印出中文；查不到就印「查無此字」。

## 第 8 章 函式

函式是「包好的一段功能」，寫一次就能重複用，就像接好的繼電器模組，要用時接上去就好。`def` = 定義函式，`return` = 把結果交回去。

```python
def 打招呼():
    print("你好！")
    print("歡迎學 Python")

打招呼()    # 呼叫一次，印兩行
打招呼()    # 再呼叫一次，又印兩行
```

只有 `def` 不會執行，要寫出函式名稱加 `()` 「呼叫」它才會動。

### 參數與 return

括號裡的參數是「要交給函式的資料」。`return` 把算好的結果交回去，可以存進變數或拿去繼續算。

```python
def 歐姆定律(電壓, 電阻):
    電流 = 電壓 / 電阻
    return 電流

i = 歐姆定律(12, 4)
print(i)                       # 3.0
print(歐姆定律(5, 250) * 1000)  # 20.0（毫安）
```

`print` 和 `return` 不一樣：`print` 只是顯示在螢幕上，`return` 才是把值交回去給程式用。函式執行到 `return` 就會馬上結束。

### 預設值

參數可以設預設值，呼叫時沒給就用預設的。

```python
def 計算報價(重量, 單價=0.8):
    return 重量 * 單價

print(計算報價(50))        # 40.0  ← 單價用預設 0.8
print(計算報價(50, 1.5))   # 75.0
```

### 一次回傳好幾個值

```python
def 最大最小(數字們):
    return max(數字們), min(數字們)

大, 小 = 最大最小([3, 9, 1, 7])
print(大, 小)    # 9 1
```

### 區域變數

函式**裡面**建立的變數只在函式裡有效，函式結束就消失了。要把結果帶出來，就用 `return`。

```python
def 測試():
    x = 10

測試()
print(x)    # 錯誤 NameError：外面沒有 x
```

### 練習

1. 寫 `def 面積(寬, 高):`，回傳矩形面積。
2. 寫 `def 是偶數(n):`，是偶數回傳 `True`，否則回傳 `False`。
3. 寫 `def 串聯(電阻們):`，傳入一個電阻值的串列，回傳總電阻；再寫 `def 並聯(電阻們):`，回傳 1 ÷ (1/R1 + 1/R2 + …)。

## 第 9 章 錯誤處理

程式出錯很正常，重點是看得懂錯誤訊息在說什麼。只要看兩個地方：**最後一行**（錯誤種類）和 **line 後面的數字**（第幾行）。

### 看懂錯誤訊息

```
Traceback (most recent call last):
  File "C:\python練習\ch9.py", line 3, in <module>
    print(10 / 數字)
          ~~~^~~~
ZeroDivisionError: division by zero
```

- `Traceback ...`：錯誤訊息固定的開頭，不用管。
- `line 3`：錯在第 3 行，下一行還會把那行印出來，`^` 指的就是出問題的地方。
- 最後一行冒號**前面**是錯誤種類（這裡是「除以 0」），冒號**後面**是英文說明。常見種類的中文意思請查附錄的「常見錯誤訊息對照表」。

看不懂的話，把整段錯誤訊息和程式碼一起貼給 Claude，請它用中文解釋。

### try / except：預先接住錯誤

`try` = 試試看，`except` = 如果出了這種錯就改做這些。程式就不會因為使用者亂輸入而當掉。

```python
try:
    數字 = int(input("輸入整數："))
    print(100 / 數字)
except ValueError:
    print("你輸入的不是整數")
except ZeroDivisionError:
    print("不能除以 0")
```

搭配 `while True`，可以一直要求重新輸入，直到輸入正確為止：

```python
while True:
    try:
        數字 = int(input("輸入整數："))
        break                      # 沒出錯才會執行到這裡
    except ValueError:
        print("不是整數，請重新輸入")
print(f"你輸入的是 {數字}")
```

### 除錯小技巧

- 在可疑的地方加 `print()` 印出變數，看看值是不是你以為的。
- 一次只改一個地方就執行一次，比較容易找到是哪裡錯。
- 錯誤有時出在報錯那行的**上一行**，例如上一行少了右括號。

### 練習

1. 故意寫出會產生 `NameError`、`TypeError`、`ZeroDivisionError` 的程式，看看錯誤訊息長什麼樣子。
2. 改寫第 4 章練習 1：輸入的不是整數時，提示並要求重新輸入。
3. 找出下面這段的 3 個錯誤：

```python
價格 = input("價格：")
if 價格 > 100
print("太貴了")
```

## 第 10 章 檔案讀寫

程式結束後變數就消失了，要把資料留下來就寫進檔案。`open` = 打開檔案，搭配 `with` 用，做完會自動關檔。檔案會出現在 VS Code 開啟的那個資料夾裡。

| 模式 | 意思 | 注意 |
| --- | --- | --- |
| `"r"` | 讀取 | 檔案不存在會出現 `FileNotFoundError` |
| `"w"` | 寫入 | **會清掉舊內容**重寫；檔案不存在就新建 |
| `"a"` | 附加 | 接在舊內容後面寫，適合做紀錄 |

有中文就一定要加 `encoding="utf-8"`，不然在 Windows 上可能變成亂碼或報錯。

### 寫入與讀取

```python
# 寫入（\n 代表換行）
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("第一行\n")
    f.write("第二行\n")

# 整個讀出來
with open("notes.txt", "r", encoding="utf-8") as f:
    內容 = f.read()
print(內容)

# 一行一行讀
with open("notes.txt", "r", encoding="utf-8") as f:
    for 行 in f:
        print(行.strip())    # strip() 去掉行尾的換行符號
```

附加模式適合留紀錄，每執行一次就多一行：

```python
with open("log.txt", "a", encoding="utf-8") as f:
    f.write("溫度 30 度\n")
```

### CSV 檔（Excel 打得開的表格）

CSV 是用逗號分開欄位的文字檔，可以直接用 Excel 開。`import csv` 是載入 Python 內建的 CSV 工具（第 11 章會講 import）。

```python
import csv

訂單 = [
    ["名字", "材料", "重量"],
    ["小明", "PLA", 35],
    ["小華", "PETG", 52],
]

# 寫入：utf-8-sig 讓 Excel 正確顯示中文，newline="" 避免多出空白行
with open("orders.csv", "w", encoding="utf-8-sig", newline="") as f:
    writer = csv.writer(f)
    writer.writerows(訂單)

# 讀取：每一列都是一個串列
with open("orders.csv", "r", encoding="utf-8-sig") as f:
    reader = csv.reader(f)
    for 列 in reader:
        print(列)          # ['小明', 'PLA', '35']
```

讀回來的每個格子都是文字，要計算記得用 `int()` 或 `float()` 轉換。

### 練習

1. 讓使用者輸入 3 行文字，存進 `diary.txt`，再讀出來印在螢幕上。
2. 每執行一次程式，就在 `log.txt` 最後面加一行「執行了一次」。
3. 讀取上面的 `orders.csv`，算出所有訂單的總重量（要跳過第一列標題）。

## 第 11 章 模組與套件

模組是別人（或你自己）寫好的一堆函式，`import` = 載入。Python 內建很多模組，其他的可以用 pip 下載，就像 Arduino 裝函式庫。

### import 的三種寫法

```python
import math                # 整個載入，用的時候要寫 math.xxx
print(math.sqrt(16))       # 4.0（開根號）

from math import pi        # 只載入需要的，直接用名字
print(pi)                  # 3.141592653589793

import random as r         # 載入並取一個短的別名
print(r.randint(1, 6))     # 1～6 隨機整數
```

### 常用的內建模組

| 模組 | 用途 | 常用功能 |
| --- | --- | --- |
| `math` | 數學 | `sqrt()` 開根號、`pi` 圓周率、`sin()`/`cos()` 三角函數、`ceil()` 無條件進位 |
| `random` | 隨機 | `randint(a, b)` a～b 隨機整數、`choice(串列)` 隨機選一個 |
| `time` | 時間 | `sleep(秒)` 暫停、`time()` 現在的秒數 |
| `datetime` | 日期 | `datetime.now()` 現在的日期時間 |
| `csv` | 表格檔 | 第 10 章用過 |

```python
import time
from datetime import datetime

for i in range(3, 0, -1):
    print(i)
    time.sleep(1)      # 暫停 1 秒；注意 Arduino 的 delay(1000) 是毫秒，這裡是秒

現在 = datetime.now()
print(現在.strftime("%Y-%m-%d %H:%M:%S"))   # 例如 2026-11-27 14:30:05
```

### 用 pip 安裝套件

在 VS Code 下方的終端機輸入（不是寫在 .py 裡）：

```
python -m pip install pyserial
```

看到 `Successfully installed` 就是裝好了。`pyserial` 是第 13 章要用的序列埠套件。

### 自己寫模組

任何 `.py` 檔都可以當模組。在同一個資料夾建 `circuit.py`：

```python
# circuit.py
def 歐姆定律(電壓, 電阻):
    return 電壓 / 電阻
```

再在另一個檔案裡用它：

```python
# main.py
import circuit
print(circuit.歐姆定律(12, 4))    # 3.0
```

**常見陷阱**：自己的檔案不要取跟模組一樣的名字，例如 `random.py`、`math.py`、`serial.py`。不然 `import` 會載入到你自己的檔案，出現奇怪的錯誤。

### 練習

1. 用 `random.choice()` 做抽籤程式：從 5 個名字裡隨機抽 1 個。
2. 輸入半徑，用 `math.pi` 算圓面積，印到小數第 2 位。
3. 把第 8 章練習 3 的 `串聯`、`並聯` 放進 `circuit.py`，在 `main.py` 裡 import 來用。

## 第 12 章（進階）類別與物件

類別（class）是設計圖，物件是照設計圖做出來的實體。就像「繼電器」是一種規格，配電盤上的 K1、K2 是一個一個實際的繼電器，各自有自己的狀態。類別把「資料」和「動作」包在一起，C++ 也用同樣的觀念。

```python
class 繼電器:
    def __init__(self, 名稱, 線圈電壓):
        self.名稱 = 名稱
        self.線圈電壓 = 線圈電壓
        self.狀態 = False          # 一開始是釋放的

    def 激磁(self):
        self.狀態 = True
        print(f"{self.名稱} 吸合")

    def 失磁(self):
        self.狀態 = False
        print(f"{self.名稱} 釋放")

    def 顯示(self):
        if self.狀態:
            print(f"{self.名稱}（{self.線圈電壓}V）：ON")
        else:
            print(f"{self.名稱}（{self.線圈電壓}V）：OFF")


k1 = 繼電器("K1", 24)      # 照設計圖做出 K1
k2 = 繼電器("K2", 110)     # 再做一個 K2

k1.激磁()     # K1 吸合
k1.顯示()     # K1（24V）：ON
k2.顯示()     # K2（110V）：OFF  ← K2 不受 K1 影響
```

| 名詞 | 意思 |
| --- | --- |
| `class` | 定義一張設計圖 |
| `__init__` | 建立物件時自動執行的初始設定（前後各**兩條**底線） |
| `self` | 「這個物件自己」；類別裡每個函式的第一個參數都要寫它，呼叫時不用給 |
| 屬性 | `self.狀態` 這種，物件自己的資料 |
| 方法 | 寫在類別裡的函式，物件會做的動作，用 `物件.方法()` 呼叫 |

### 繼承：在舊設計圖上加功能

計時繼電器也是繼電器，只是多了「延遲」。用繼承就不用全部重寫：括號裡寫要繼承的類別，`super()` 代表「父類別（舊設計圖）」。

```python
import time

class 計時繼電器(繼電器):
    def __init__(self, 名稱, 線圈電壓, 秒數):
        super().__init__(名稱, 線圈電壓)   # 舊的初始設定照做
        self.秒數 = 秒數                    # 再加上新的屬性

    def 激磁(self):                         # 覆蓋舊的「激磁」
        print(f"{self.名稱} 計時 {self.秒數} 秒…")
        time.sleep(self.秒數)
        super().激磁()                       # 時間到再執行舊的吸合動作

tr = 計時繼電器("TR1", 24, 3)
tr.激磁()     # 等 3 秒後印出「TR1 吸合」
tr.顯示()     # 顯示()沒有重寫，直接用繼電器的
```

### 練習

1. 寫 `class 學生`，有「名字」「分數」兩個屬性，和 `是否及格()` 方法（60 分以上回傳 `True`）。
2. 寫 `class 馬達`，有 `啟動()`、`停止()`、`顯示狀態()`，再加一個「轉速」屬性和 `設定轉速(rpm)` 方法：超過 3000 就印「超過上限」且不改轉速。
3. （挑戰）用串列裝 5 個 `繼電器` 物件（K1～K5），用 `for` 把它們全部激磁，再全部顯示。

## 第 13 章（進階）實戰專題

這章把前面學的東西組合成真的能用的程式。先照著打、跑成功，再試著加功能。

### 專題 A：3D 列印報價計算器

用到：字典（第 7 章）、函式（第 8 章）、try/except（第 9 章）、CSV（第 10 章）。每筆報價會自動存進 `quotes.csv`，可以用 Excel 打開。價格都是範例數字，請改成你自己的。

```python
import csv
from datetime import datetime

# 範例價格：請改成你自己的價目
材料單價 = {"PLA": 0.8, "PETG": 1.0, "TPU": 1.5}   # 元 / 公克
機時單價 = 10      # 元 / 小時
最低收費 = 50      # 元


def 輸入數字(提示):
    while True:
        try:
            return float(input(提示))
        except ValueError:
            print("請輸入數字")


def 計算報價(材料, 重量, 時數):
    價格 = 材料單價[材料] * 重量 + 機時單價 * 時數
    return max(價格, 最低收費)      # 兩個取大的：不到最低收費就收最低收費


def 存紀錄(名字, 材料, 重量, 時數, 價格):
    時間 = datetime.now().strftime("%Y-%m-%d %H:%M")
    with open("quotes.csv", "a", encoding="utf-8-sig", newline="") as f:
        writer = csv.writer(f)
        writer.writerow([時間, 名字, 材料, 重量, 時數, 價格])


while True:
    print("\n=== 3D 列印報價 ===")
    名字 = input("客人名字（直接按 Enter 結束）：")
    if 名字 == "":
        break

    print("可選材料：")
    for 名稱, 單價 in 材料單價.items():
        print(f"  {名稱}：每克 {單價} 元")

    材料 = input("材料：").upper()      # upper() 把小寫轉大寫，打 pla 也可以
    if 材料 not in 材料單價:
        print("沒有這種材料，重新來一次")
        continue

    重量 = 輸入數字("重量（公克）：")
    時數 = 輸入數字("列印時間（小時）：")
    價格 = round(計算報價(材料, 重量, 時數))   # round() 四捨五入到整數

    print(f"{名字} 的報價：{價格} 元")
    存紀錄(名字, 材料, 重量, 時數, 價格)

print("結束，紀錄已存在 quotes.csv")
```

例如 PLA 35 公克、印 2.5 小時：0.8 × 35 + 10 × 2.5 = 53 元。

**自己加功能：** 多件打折（例如 3 件以上 9 折）、加急件費、讀取 `quotes.csv` 算出這個月的總收入。

### 專題 B：用 Python 和 ESP32 對話

ESP32 和電腦用 USB 線連起來就是一個序列埠，跟 Arduino IDE 的序列埠監控視窗一樣。先照第 11 章裝好 `pyserial`。

**B1：讀 ESP32 傳來的感測值**

ESP32 端（Arduino，每 0.5 秒送出 GPIO 34 的類比值）：

```cpp
void setup() {
  Serial.begin(115200);
}

void loop() {
  int value = analogRead(34);
  Serial.println(value);
  delay(500);
}
```

電腦端（Python）：

```python
import serial

埠 = serial.Serial("COM3", 115200, timeout=1)   # COM3 要改成你的序列埠

try:
    while True:
        資料 = 埠.readline().decode("utf-8", errors="ignore").strip()
        if 資料 == "":
            continue
        try:
            數值 = int(資料)
        except ValueError:
            continue                 # 收到不是數字的雜訊就跳過
        電壓 = 數值 / 4095 * 3.3
        print(f"ADC {數值}，約 {電壓:.2f} V")
except KeyboardInterrupt:            # 按 Ctrl + C 停止時會跳到這裡
    print("停止讀取")
finally:                             # finally：不管怎樣最後一定會做
    埠.close()
```

- `readline()` 讀一行，`decode()` 把收到的位元組轉成文字，`strip()` 去掉換行。
- ESP32 的 ADC 是 12 位元（0～4095），所以電壓 ≈ 數值 ÷ 4095 × 3.3。

**B2：從 Python 送指令控制 ESP32**

ESP32 端（很多開發板的內建 LED 在 GPIO 2）：

```cpp
void setup() {
  Serial.begin(115200);
  pinMode(2, OUTPUT);
}

void loop() {
  if (Serial.available()) {
    String cmd = Serial.readStringUntil('\n');
    cmd.trim();
    if (cmd == "ON")  digitalWrite(2, HIGH);
    if (cmd == "OFF") digitalWrite(2, LOW);
  }
}
```

電腦端（Python）：

```python
import serial
import time

埠 = serial.Serial("COM3", 115200, timeout=1)
time.sleep(2)     # 打開序列埠時 ESP32 可能會重開機，先等它開好

while True:
    指令 = input("輸入 ON / OFF（Q 離開）：").upper()
    if 指令 == "Q":
        break
    埠.write((指令 + "\n").encode("utf-8"))   # encode() 把文字轉成位元組送出去

埠.close()
```

**注意事項：**

- COM 幾可以在 Arduino IDE 的「連接埠」選單或 Windows「裝置管理員」裡看到。
- 一個序列埠同時只能被一個程式打開。Python 報錯「Access is denied」時，先關掉 Arduino IDE 的序列埠監控視窗。
- 兩邊的鮑率（115200）要一樣。
- 進一步：把 B1 讀到的數值加上時間存成 CSV（第 10 章），就能用 Excel 畫出變化曲線。

## 附錄

### A. 關鍵字中英對照表

| 代號 | 中文意思 | 章 |
| --- | --- | --- |
| `print` | 印出到螢幕 | 1 |
| `input` | 讓使用者輸入（拿到的是文字） | 4 |
| `int` / `float` / `str` / `bool` | 整數 / 小數 / 文字 / 對錯 | 2 |
| `True` / `False` | 對 / 錯 | 2 |
| `type` | 查型別 | 2 |
| `and` / `or` / `not` | 而且 / 或者 / 相反 | 3 |
| `if` / `elif` / `else` | 如果 / 否則如果 / 否則 | 5 |
| `for` … `in` | 對裡面的每一個重複做 | 6 |
| `range` | 產生一串數字 | 6 |
| `while` | 條件成立就一直做 | 6 |
| `break` / `continue` | 跳出迴圈 / 跳到下一圈 | 6 |
| `len` / `max` / `min` / `sum` | 個數 / 最大 / 最小 / 總和 | 7 |
| `append` / `remove` | 加到最後 / 刪掉 | 7 |
| `def` / `return` | 定義函式 / 交回結果 | 8 |
| `try` / `except` / `finally` | 試試看 / 出錯時做 / 最後一定做 | 9、13 |
| `with` `open` | 打開檔案，用完自動關 | 10 |
| `import` / `from` / `as` | 載入 / 從…載入 / 取別名 | 11 |
| `class` / `self` / `__init__` | 設計圖 / 物件自己 / 初始設定 | 12 |
| `super` | 父類別（舊設計圖） | 12 |

### B. 常見錯誤訊息對照表

| 錯誤名稱 | 中文意思 | 常見原因 |
| --- | --- | --- |
| `SyntaxError` | 語法錯誤 | 少冒號、括號或引號沒成對、用了全形符號（訊息裡有 `invalid character`） |
| `IndentationError` | 縮排錯誤 | if、for、def 下一行沒縮排，或空格數不一致 |
| `NameError` | 名字不存在 | 打錯字、大小寫不同、還沒建立就先用 |
| `TypeError` | 型別不對 | 文字加數字、參數給太多或太少 |
| `ValueError` | 值不對 | `int("abc")` 這種轉不過去的轉換 |
| `ZeroDivisionError` | 除以 0 | 除數是 0 |
| `IndexError` | 編號超出範圍 | 串列只有 4 個卻拿 `[4]`（最後一個是 `[3]`） |
| `KeyError` | 字典沒有這個鍵 | 鍵打錯或還沒加進去 |
| `AttributeError` | 沒有這個屬性或方法 | 方法名稱打錯、物件型別不是你以為的 |
| `FileNotFoundError` | 找不到檔案 | 檔名打錯、檔案不在 VS Code 開的資料夾裡 |
| `ModuleNotFoundError` | 找不到模組 | 還沒 pip install、模組名稱打錯 |
| `PermissionError` | 沒有權限 | 檔案正被 Excel 開著、序列埠被別的程式佔用 |

### C. 練習題參考答案

答案不只一種寫法，結果對就算對。

**第 1 章**：(2) 分別印出 `3 * 4` 和 `12`。(3) 少了右邊的引號，改成 `print("今天天氣很好")`。

**第 2 章**：(1) `print(寬 * 高)` 印出 `300`。(2) 印出 `555`，文字乘 3 是重複 3 次。(3) `print(float("3.7") + 1.3)` 印出 `5.0`。

**第 3 章**：(1) `135 // 60` = 2、`135 % 60` = 15，就是 2 小時 15 分。(2) `print((5 - 2) / 0.02)` 印出 `150.0`。(3) `False`、`True`、`True`。

**第 4 章**：(3) `input` 拿到的是文字，文字不能加數字；改成 `print(int(x) + 1)`。

```python
# 4-1
a = int(input("A："))
b = int(input("B："))
print(f"{a} + {b} = {a + b}")

# 4-2
c = float(input("攝氏："))
print(f"華氏 {c * 9 / 5 + 32:.1f}")
```

**第 5 章**

```python
# 5-1
分數 = int(input("分數："))
if 分數 >= 90:
    print("A")
elif 分數 >= 80:
    print("B")
elif 分數 >= 70:
    print("C")
else:
    print("要加油")

# 5-2
n = int(input("整數："))
if n % 2 == 0:
    print("偶數")
else:
    print("奇數")

# 5-3（1900 不是閏年，2000 和 2024 是）
年 = int(input("年份："))
if (年 % 4 == 0 and 年 % 100 != 0) or 年 % 400 == 0:
    print("閏年")
else:
    print("不是閏年")
```

**第 6 章**

```python
# 6-1
for i in range(1, 11):
    print(i ** 2)

# 6-2
for i in range(1, 10):
    for j in range(1, 10):
        print(f"{i} x {j} = {i * j}")

# 6-3
答案 = 37
次數 = 0
while True:
    猜 = int(input("猜一個數字："))
    次數 += 1
    if 猜 > 答案:
        print("太大")
    elif 猜 < 答案:
        print("太小")
    else:
        print(f"答對了！你猜了 {次數} 次")
        break
```

**第 7 章**

```python
# 7-1
同學 = ["小明", "小華", "小美", "小強", "小婷"]
編號 = 1
for 名字 in 同學:
    print(f"{編號}. {名字}")
    編號 += 1

# 7-2
數字們 = []
for i in range(5):
    數字們.append(float(input("數字：")))
print(max(數字們), min(數字們), sum(數字們) / len(數字們))

# 7-3
字典 = {"if": "如果", "for": "重複", "print": "印出"}
字 = input("英文關鍵字：")
if 字 in 字典:
    print(字典[字])
else:
    print("查無此字")
```

**第 8 章**

```python
def 面積(寬, 高):
    return 寬 * 高

def 是偶數(n):
    return n % 2 == 0          # 比較的結果本來就是 True / False

def 串聯(電阻們):
    return sum(電阻們)

def 並聯(電阻們):
    倒數和 = 0
    for r in 電阻們:
        倒數和 += 1 / r
    return 1 / 倒數和

print(並聯([6, 3]))     # 2.0
```

**第 9 章**：(3) 三個錯：`input` 沒轉成數字、`if` 那行少冒號、`print` 沒縮排。

```python
價格 = int(input("價格："))
if 價格 > 100:
    print("太貴了")
```

**第 10 章**

```python
# 10-1
with open("diary.txt", "w", encoding="utf-8") as f:
    for i in range(3):
        f.write(input("輸入一行：") + "\n")
with open("diary.txt", "r", encoding="utf-8") as f:
    print(f.read())

# 10-3（結果是 87.0）
import csv
總重量 = 0
with open("orders.csv", "r", encoding="utf-8-sig") as f:
    for 列 in csv.reader(f):
        if 列[0] == "名字":      # 跳過標題列
            continue
        總重量 += float(列[2])
print(f"總重量 {總重量} 公克")
```

**第 11 章**：(1) `print(random.choice(名單))`。(2) `print(f"{math.pi * r ** 2:.2f}")`。(3) `main.py` 裡 `import circuit` 後用 `circuit.並聯([6, 3])`。

**第 12 章**

```python
# 12-1
class 學生:
    def __init__(self, 名字, 分數):
        self.名字 = 名字
        self.分數 = 分數

    def 是否及格(self):
        return self.分數 >= 60

# 12-2
class 馬達:
    def __init__(self):
        self.運轉中 = False
        self.轉速 = 0

    def 啟動(self):
        self.運轉中 = True

    def 停止(self):
        self.運轉中 = False

    def 設定轉速(self, rpm):
        if rpm > 3000:
            print("超過上限")
        else:
            self.轉速 = rpm

    def 顯示狀態(self):
        if self.運轉中:
            print(f"運轉中，{self.轉速} rpm")
        else:
            print("停止")

# 12-3（接在第 12 章的 繼電器 類別後面）
繼電器們 = []
for i in range(1, 6):
    繼電器們.append(繼電器(f"K{i}", 24))
for k in 繼電器們:
    k.激磁()
for k in 繼電器們:
    k.顯示()
```

### D. 下一步：學 C++

第 1～12 章都能自己寫出來後，就可以開始學 C++。變數、if、迴圈、函式、class 的觀念完全一樣，只是寫法不同。

| 項目 | Python | C++ |
| --- | --- | --- |
| 區分區塊 | 縮排 | `{ }` |
| 行尾 | 什麼都不用 | 要加 `;` |
| 變數 | `x = 5` | 要先寫型別：`int x = 5;` |
| 印出 | `print(x)` | `std::cout << x;` |
| 執行 | 直接跑 | 先「編譯」成執行檔再跑 |

C++ 多出來的重點是型別宣告、指標與參考、記憶體管理和編譯流程，學會這些，ESP32 韌體會寫得更穩。工具可以裝 Visual Studio Community，或是在 VS Code 加裝 C/C++ 擴充功能和編譯器。

資料來源：[Python install manager（python.org）](https://www.python.org/downloads/latest/pymanager/)
