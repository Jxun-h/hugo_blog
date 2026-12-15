---
author: ["Jxun-h"]
title: "[BOJ] 3058 짝수를 찾아라 with Python"
date: "2026-12-15 18:12:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3058" target="_blank">BOJ 3058 짝수를 찾아라</a>

<br>

### 💡 조건

1.  자연수 **7개**가 주어진다. 이런 테스트 데이터가 T개 들어온다.

2.  이 중 **짝수만 골라 합**과 **짝수들 중 최솟값**을 공백으로 구분해 출력한다.

3.  7개 중 적어도 하나는 짝수이고, 수는 1 이상 100 이하다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
1 2 3 4 5 6 7
13 78 39 42 54 93 86
```

#### 실행결과 1

```py
12 2
260 42
```

<br>

### ⌨️ 문제 풀이

1.  2576(홀수)과 같은 구조인데, **짝수**를 고르고 테스트 케이스가 여러 개라는 점이 다르다.

2.  리스트 컴프리헨션으로 짝수만 걸러 냈다.

    ```py
    brr = [x for x in arr if x % 2 == 0]
    ```

3.  합은 `sum`, 최솟값은 `min` 으로 구해 한 줄에 같이 출력한다.

4.  **짝수가 적어도 하나 있다**는 조건이 있어 빈 리스트를 걱정하지 않아도 된다.
    2576에서는 이 조건이 없어 따로 처리해야 했다.

5.  테스트 케이스 수만큼 반복하며 줄마다 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

t = int(stdin.readline().rstrip())

for step in range(t):
    arr = list(map(int, stdin.readline().rstrip().split()))
    brr = [x for x in arr if x % 2 == 0]
    print(sum(brr), min(brr))
```

<br>

### 💾 느낀점

비슷한 문제를 먼저 풀어 둔 덕분에 조건만 바꿔 그대로 쓸 수 있었다.
짝수가 반드시 하나는 있다는 한 줄 때문에 예외 처리가 통째로 사라지는 것이 재미있었다.
