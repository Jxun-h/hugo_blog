---
author: ["Jxun-h"]
title: "[BOJ] 6768 Don’t pass me the ball! with Python"
date: "2026-12-15 20:54:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "조합론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6768" target="_blank">BOJ 6768 Don’t pass me the ball!</a>

<br>

### 💡 조건

1.  골을 넣기 전 **네 명이 차례로** 공을 만지는데, 등번호가 **엄격히 증가**해야 한다.

2.  마지막(가장 큰 번호)이 득점자이고, 그 번호 **J**가 주어진다.

3.  가능한 조합의 수를 출력한다.

4.  **수학, 조합론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
2
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
90
```

#### 실행결과 3

```py
113564
```

<br>

### ⌨️ 문제 풀이

1.  득점자가 J로 정해져 있으므로, 앞의 세 명은 **J보다 작은 번호에서** 고르면 된다.

2.  번호가 증가하는 순서로 고정되므로 **순서를 따질 필요가 없다.**
    즉 `J-1`개 중 3개를 고르는 **조합** `C(J-1, 3)` 이다.

    ```py
    print(int(math.factorial(n-1) / (math.factorial(n-1-3) * math.factorial(3))))
    ```

3.  J가 4보다 작으면 앞에 세 명을 둘 수 없으므로 0이다.

4.  순서가 정해진 조건이 나오면 **조합으로 바꿔 생각**하는 것이 보통이다.

5.  `math.comb(J-1, 3)` 으로 쓰면 더 분명하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import math

n = int(stdin.readline().rstrip())

if n < 4:
    print(0)

else:
    print(int(math.factorial(n-1) / (math.factorial(n-1-3) * math.factorial(3))))
```

<br>

### 💾 느낀점

"번호가 증가하는 순서"라는 조건 덕분에 순열이 아니라 조합이 된다는 점이 핵심이었다.
네 명 중 한 명이 고정돼 있어 결국 세 명을 고르는 문제로 줄어든다.
