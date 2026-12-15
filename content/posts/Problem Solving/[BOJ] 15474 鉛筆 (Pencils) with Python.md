---
author: ["Jxun-h"]
title: "[BOJ] 15474 鉛筆 (Pencils) with Python"
date: "2026-12-15 19:36:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15474" target="_blank">BOJ 15474 鉛筆 (Pencils)</a>

<br>

### 💡 조건

1.  연필을 **N자루 이상** 사야 한다.

2.  세트 X는 **A자루에 B엔**, 세트 Y는 **C자루에 D엔**이다.

3.  **한 종류의 세트만** 골라 여러 개 살 수 있다.

4.  필요한 금액의 **최솟값**을 출력한다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 3 100 5 180
```

#### 실행결과 1

```py
360
```

#### 예제 2

```py
6 2 200 3 300
```

#### 실행결과 2

```py
600
```

<br>

### ⌨️ 문제 풀이

1.  세트를 섞어 살 수 없으므로 **두 경우를 각각 계산해 더 싼 쪽**을 고르면 된다.

2.  N자루 이상이어야 하므로 세트 개수는 **올림 나눗셈**이다.

    ```py
    if n % a != 0:
        t1 = n // a + 1
    else:
        t1 = n // a
    ```

3.  각 경우의 금액은 세트 개수 × 세트 가격이다.

    ```py
    print(min(t1 * b, t2 * d))
    ```

4.  올림 나눗셈은 `-(-n // a)` 로도 쓸 수 있다.

5.  "N자루 이상"이므로 남는 연필이 생겨도 괜찮다는 점이 올림의 근거다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, a, b, c, d = map(int, stdin.readline().split())
t1, t2 = 0, 9
if n % a != 0:
    t1 = n // a + 1
else:
    t1 = n // a

if n % c != 0:
    t2 = n // c + 1
else:
    t2 = n // c

print(min(t1 * b, t2 * d))
```

<br>

### 💾 느낀점

두 선택지를 각각 계산해 비교하는 문제라, 올림 나눗셈만 맞추면 끝났다.
일본어 문제지만 수식과 예제를 보면 조건이 분명해서 해석에 오래 걸리지는 않았다.
