---
author: ["Jxun-h"]
title: "[BOJ] 25600 Triathlon with Python"
date: "2026-12-18 11:10:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25600" target="_blank">BOJ 25600 Triathlon</a>

<br>

### 💡 조건

1.  참가자 수 **N** (1 ≤ N ≤ 1,000)과 각 참가자의 세 영역 점수 **a, d, g**가 주어진다.

2.  점수는 `a × (d + g)` 로 계산하되, **`a == d + g`** 인 경우 점수를 **2배**로 계산한다.

3.  참가자 중 가장 높은 점수를 출력한다.

4.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1 0 1
5 2 3
5 5 4
0 1 4
3 7 2
```

#### 실행결과 1

```py
50
```

<br>

### ⌨️ 문제 풀이

1.  최고 점수를 저장할 `ans = 0` 을 초기화한다.

2.  각 참가자의 `a, d, g` 를 입력받아 `a == d + g` 이면 `a * (d + g) * 2`, 아니면 `a * (d + g)` 로 `ans` 의 최댓값을 갱신한다.

    ```py
    if a == d + g:
        ans = max(a * (d + g) * 2, ans)
    else:
        ans = max(ans, a * (d + g))
    ```

3.  모든 참가자를 확인한 뒤 `ans` 를 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ans = 0

for _ in range(int(stdin.readline())):
    a, d, g = map(int, stdin.readline().split())

    if a == d + g:
        ans = max(a * (d + g) * 2, ans)
    else:
        ans = max(ans, a * (d + g))

print(ans)
```

<br>

### 💾 느낀점

참가자마다 조건에 따라 점수를 계산해 최댓값을 갱신하는 단순 구현 문제였다.
`a == d + g` 일 때 두 배가 되는 보너스 조건만 빠뜨리지 않고 분기했다.
