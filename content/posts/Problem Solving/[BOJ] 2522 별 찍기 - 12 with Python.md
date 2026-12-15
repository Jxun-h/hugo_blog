---
author: ["Jxun-h"]
title: "[BOJ] 2522 별 찍기 - 12 with Python"
date: "2026-12-15 17:45:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2522" target="_blank">BOJ 2522 별 찍기 - 12</a>

<br>

### 💡 조건

1.  예제를 보고 규칙을 찾아 별을 찍는다.

2.  별이 1개에서 N개까지 늘었다가 다시 1개까지 줄어드는 모양이고,
    **오른쪽 기준으로 정렬**돼 전체가 2×N-1줄이다.

3.  N은 1 이상 100 이하이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
```

#### 실행결과 1

```py
  *
 **
***
 **
  *
```

<br>

### ⌨️ 문제 풀이

1.  공백 수를 담는 변수 `s` 를 두고 줄마다 직접 늘리고 줄였다.

2.  위쪽은 공백이 N-1개에서 0개까지 줄고, 별은 1개에서 N개까지 는다.

    ```py
    s = n - 1
    for x in range(1, n+1):
        print(' ' * s + '*' * x)
        s -= 1
    ```

3.  위쪽이 끝나면 `s` 가 -1이 되어 있다.
    아래쪽 첫 줄의 공백은 1개여야 하므로 2를 더해 맞췄다.

4.  아래쪽은 별을 N-1개부터 1개까지 줄이면서 공백을 한 칸씩 늘린다.

5.  공백과 별의 합이 항상 N이라는 점을 이용하면 `s` 없이 `n - x` 로도 쓸 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
s = n - 1

for x in range(1, n+1):
    print(' ' * s + '*' * x)
    s -= 1

s += 2
for x in reversed(range(1, n)):
    print(' ' * s + '*' * x)
    s += 1
```

<br>

### 💾 느낀점

공백 변수를 직접 들고 다니다 보니 위아래가 바뀌는 지점에서 값을 보정해야 했다.
줄 번호로 공백을 바로 계산하는 쪽이 보정 없이 끝나서 더 깔끔하다는 걸 쓰면서 알게 됐다.
