---
author: ["Jxun-h"]
title: "[BOJ] 10170 NFC West vs North with Python"
date: "2026-12-09 10:51:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10170" target="_blank">BOJ 10170 NFC West vs North</a>

<br>

### 💡 조건

1.  입력이 **없다.**

2.  NFC 서부와 북부 디비전 순위를 **예제와 똑같이** 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py

```

#### 실행결과 1

```py
NFC West       W   L  T
-----------------------
Seattle        13  3  0
San Francisco  12  4  0
Arizona        10  6  0
St. Louis      7   9  0

NFC North      W   L  T
-----------------------
Green Bay      8   7  1
Chicago        8   8  0
Detroit        7   9  0
Minnesota      5  10  1
```

<br>

### ⌨️ 문제 풀이

1.  입력이 없고 출력이 정해져 있으므로 **그대로 적어 출력하면** 된다.

2.  여러 줄을 한 번에 내보내야 하므로 **삼중 따옴표 문자열**을 쓴다.
    줄바꿈을 따로 적지 않아도 적은 모양 그대로 나간다.

3.  표의 모양이 **공백 개수까지 정확히** 맞아야 하므로 예제를 그대로 옮긴다.

4.  이런 문제는 눈으로 보고 옮기면 공백을 틀리기 쉬워서, 예제를 복사해 붙이는 편이 안전하다.

5.  마지막 줄 뒤에 빈 줄이 더 붙지 않도록 문자열의 끝도 그대로 맞춘다.

<br>

### 🖥 소스 코드

```py
print('''NFC West       W   L  T
-----------------------
Seattle        13  3  0
San Francisco  12  4  0
Arizona        10  6  0
St. Louis      7   9  0

NFC North      W   L  T
-----------------------
Green Bay      8   7  1
Chicago        8   8  0
Detroit        7   9  0
Minnesota      5  10  1''')
```

<br>

### 💾 느낀점

알고리즘이 하나도 없는 문제지만, 공백 하나가 틀리면 바로 오답이 된다.
출력 형식 자체가 답인 문제에서는 직접 타이핑하지 않는 것이 가장 확실한 방법이었다.
