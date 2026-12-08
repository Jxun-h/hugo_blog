---
author: ["Jxun-h"]
title: "[BOJ] 16922 로마 숫자 만들기 with Python"
date: "2026-12-08 09:04:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16922" target="_blank">BOJ 16922 로마 숫자 만들기</a>

<br>

### 💡 조건

1.  로마 숫자에서는 수를 나타내기 위해 **I, V, X, L** 을 사용한다. 각 문자는 **1, 5, 10, 50** 을 의미한다.

2.  문자열이 나타내는 값은 각 문자가 의미하는 수를 **모두 합한 값**이다.  
    예를 들어 `XXXV` 는 35, `IXI` 는 12를 의미한다.

3.  실제 로마 숫자와 달리 이 문제에서는 **문자의 순서를 신경 쓰지 않는다.**  
    `IX` 는 9가 아니라 11이다.

4.  첫째 줄에 사용할 수 있는 문자의 개수 N (1 ≤ N ≤ 20)이 주어진다.

5.  로마 숫자 **N개를 사용해서 만들 수 있는 서로 다른 수의 개수**를 출력한다.

6.  **백트래킹, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
2
```

#### 실행결과 2

```py
10
```

#### 예제 3

```py
10
```

#### 실행결과 3

```py
244
```

<br>

### ⌨️ 문제 풀이

1.  순서를 신경 쓰지 않으므로 **어떤 문자를 몇 개씩 썼는지**만 중요하다.  
    즉 1, 5, 10, 50 중에서 **중복을 허용해 N개를 고르는 조합**이다.

2.  그런 조합의 개수는 C(N+3, 3) 이고, N이 20이면 1,771가지뿐이다. 전부 만들어 봐도 된다.

3.  파이썬에는 그걸 그대로 해 주는 함수가 있다.

    ```py
    from itertools import combinations_with_replacement
    for comb in list(combinations_with_replacement(rome, n)):
    ```

4.  조합마다 합을 구하고 **처음 나온 값이면 센다.**  
    서로 다른 조합이 같은 합을 낼 수 있기 때문이다. `5 + 5` 와 `10` 이 그 예다.

5.  중복 판정은 `visited` 배열로 한다. 합의 최댓값이 50 × 20 = 1,000 이라 1,001칸이면 충분하다.

    ```py
    visited = [1 for _ in range(1001)]
    ...
    if visited[res]:
        visited[res] = 0
        ans += 1
    ```

6.  집합을 써도 되지만 값의 범위가 작아 배열 인덱스가 더 빠르다.

7.  N = 1 이면 조합이 네 가지라 답이 4다.

8.  N = 2 면 C(5, 3) = 10 가지 조합이 모두 다른 합을 내서 답도 10이다.

9.  N이 커질수록 같은 합을 내는 조합이 늘어나 조합 수보다 답이 작아진다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from itertools import combinations_with_replacement

n = int(stdin.readline())
rome = [1, 5, 10, 50]
visited = [1 for _ in range(1001)]
ans = 0

for comb in list(combinations_with_replacement(rome, n)):
    res = sum(comb)
    if visited[res]:
        visited[res] = 0
        ans += 1

print(ans)
```

<br>

### 💾 느낀점

1.  **순서가 중요하지 않다**는 한 줄이 문제를 조합으로 바꿔 놓았다.  
    순열이었으면 4²⁰ 이라 전혀 다른 접근이 필요했다.

2.  `combinations_with_replacement` 라는 함수를 이 문제로 처음 제대로 써 봤다.  
    "중복을 허용하는 조합"이 필요할 때 외워 두면 좋을 것 같다.

3.  서로 다른 조합이 같은 합을 낼 수 있다는 걸 놓치면 답이 조합 수와 같아져 버린다.  
    `5 + 5 = 10` 같은 경우를 떠올려야 한다.

4.  N과 M 시리즈를 풀고 나서 보니 이 문제도 결국 같은 틀이었다.  
    직접 재귀로 짰어도 몇 줄 안 됐을 것이다.
