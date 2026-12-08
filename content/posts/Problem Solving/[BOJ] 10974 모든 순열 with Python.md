---
author: ["Jxun-h"]
title: "[BOJ] 10974 모든 순열 with Python"
date: "2026-12-08 09:14:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10974" target="_blank">BOJ 10974 모든 순열</a>

<br>

### 💡 조건

1.  N이 주어졌을 때, **1부터 N까지의 수로 이루어진 순열을 사전순으로 모두 출력**한다.

2.  첫째 줄에 N(1 ≤ N ≤ 8)이 주어진다.

3.  첫째 줄부터 **N!개의 줄**에 걸쳐서 모든 순열을 사전순으로 출력한다.

4.  **백트래킹, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
```

#### 실행결과 1

```py
1 2 3
1 3 2
2 1 3
2 3 1
3 1 2
3 2 1
```

<br>

### ⌨️ 문제 풀이

1.  순열을 직접 재귀로 만들어도 되지만, 파이썬에는 `itertools.permutations` 가 있다.

2.  `permutations(range(1, n + 1), n)` 이 1부터 N까지의 수로 만든 **길이 N짜리 순열**을 전부 돌려준다.

    ```py
    from itertools import permutations
    for comb in sorted(list(permutations(range(1, n + 1), n))):
    ```

3.  `permutations` 는 **입력이 정렬되어 있으면 사전순으로** 내보낸다.  
    `range(1, n+1)` 이 이미 오름차순이라 사실 `sorted` 없이도 순서가 맞는다.

4.  그래도 `sorted` 를 한 번 걸어 두면 입력 순서에 상관없이 사전순이 보장된다.

5.  출력은 `print(*comb)` 로 공백 구분해서 한 줄씩 찍는다.

6.  N이 8이면 8! = 40,320 줄이다. 출력량이 많지만 감당할 수 있는 수준이다.

7.  N = 1 이면 순열이 `(1,)` 하나뿐이라 한 줄만 나온다.

8.  직접 짠다면 "안 쓴 수를 작은 것부터 골라 붙이고 돌아올 때 되돌리는" 백트래킹이 된다.  
    `permutations` 가 그 일을 그대로 해 준다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from itertools import permutations

n = int(stdin.readline())
for comb in sorted(list(permutations(range(1, n + 1), n))):
    print(*comb)
```

<br>

### 💾 느낀점

1.  **라이브러리가 백트래킹을 대신해 주는** 문제였다.  
    직접 짜 보는 연습도 의미가 있지만, 실전에서는 `permutations` 가 훨씬 빠르고 안전하다.

2.  `permutations` 가 사전순을 보장하는 조건이 **"입력이 정렬되어 있을 때"** 라는 걸 짚고 넘어갔다.  
    이 사실을 모르면 `sorted` 를 넣을지 말지 매번 고민하게 된다.

3.  8! 이 4만 줄이라 출력이 꽤 많다.  
    줄 수가 많은 문제는 `print` 를 반복하는 것보다 모아서 한 번에 내보내는 게 빠른데, 여기서는 그대로도 통과했다.

4.  N과 M 시리즈를 풀고 나서 보니 이 문제는 그중 가장 단순한 형태였다.
