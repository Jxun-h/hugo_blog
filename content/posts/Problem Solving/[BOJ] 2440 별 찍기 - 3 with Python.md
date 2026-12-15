---
author: ["Jxun-h"]
title: "[BOJ] 2440 별 찍기 - 3 with Python"
date: "2026-12-15 17:35:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2440" target="_blank">BOJ 2440 별 찍기 - 3</a>

<br>

### 💡 조건

1.  첫째 줄에 별 N개, 둘째 줄에 별 N-1개, ..., N번째 줄에 별 1개를 찍는다.

2.  N은 1 이상 100 이하이다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
*****
****
***
**
*
```

<br>

### ⌨️ 문제 풀이

1.  별 찍기 1번을 **거꾸로** 돌리면 된다.

2.  `range(n, 0, -1)` 로 N부터 1까지 하나씩 줄여 가며 그 수만큼 별을 찍었다.

    ```py
    for step in range(int(stdin.readline().rstrip()), 0, -1):
        print('*' * step)
    ```

3.  반복 변수 자체가 별의 개수라 따로 계산할 것이 없다.

4.  입력을 받는 부분을 `range` 안에 바로 넣어 줄 수를 줄였다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip()), 0, -1):
    print('*' * step)
```

<br>

### 💾 느낀점

`range` 의 세 번째 인자로 음수를 주면 역순이 된다는 것만 알면 1번 문제와 같은 문제다.
별 개수를 따로 세는 변수를 두지 않아도 된다는 점이 깔끔했다.
