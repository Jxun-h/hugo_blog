---
author: ["Jxun-h"]
title: "[BOJ] 25494 단순한 문제 (Small) with Python"
date: "2026-12-18 10:57:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "브루트포스", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25494" target="_blank">BOJ 25494 단순한 문제 (Small)</a>

<br>

### 💡 조건

1.  테스트 케이스 **T** (1 ≤ T ≤ 100)마다 세 양의 정수 **a, b, c** (1 ≤ a, b, c ≤ 60)가 주어진다.

2.  `1 ≤ x ≤ a`, `1 ≤ y ≤ b`, `1 ≤ z ≤ c` 이면서 **(x mod y) = (y mod z) = (z mod x)** 를 만족하는 순서쌍 `(x, y, z)` 의 개수를 출력한다.

3.  **브루트포스, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
1 2 3
3 2 4
```

#### 실행결과 1

```py
1
2
```

<br>

### ⌨️ 문제 풀이

1.  `a, b, c` 가 최대 60으로 작아서 모든 `(x, y, z)` 조합을 삼중 반복문으로 직접 확인할 수 있다.

2.  각 테스트 케이스마다 `x`, `y`, `z` 를 1부터 `a`, `b`, `c` 까지 순회하며 `x % y == y % z == z % x` 를 만족할 때마다 `ans` 를 1씩 늘린다.

    ```py
    for x in range(1, a + 1):
        for y in range(1, b + 1):
            for z in range(1, c + 1):
                if x % y == y % z == z % x:
                    ans += 1
    ```

3.  사실 세 나머지가 모두 같으려면 `x = y = z` 인 경우뿐이라 `min(a, b, c)` 로 바로 구할 수도 있지만, Small 범위에서는 완전 탐색으로도 충분히 통과한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for tc in range(int(stdin.readline())):
    a, b, c = map(int, stdin.readline().split())

    ans = 0

    for x in range(1, a + 1):
        for y in range(1, b + 1):
            for z in range(1, c + 1):
                if x % y == y % z == z % x:
                    ans += 1

    print(ans)
```

<br>

### 💾 느낀점

범위가 60 이하인 Small 문제라 조건을 그대로 삼중 반복문으로 옮겨 풀었다.
결과를 확인해 보니 결국 `x = y = z` 인 경우만 남아 `min(a, b, c)` 와 같아진다는 점도 흥미로웠다.
