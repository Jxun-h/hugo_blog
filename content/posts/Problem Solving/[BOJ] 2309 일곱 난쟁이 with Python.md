---
author: ["Jxun-h"]
title: "[BOJ] 2309 일곱 난쟁이 with Python"
date: "2026-12-09 08:42:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2309" target="_blank">BOJ 2309 일곱 난쟁이</a>

<br>

### 💡 조건

1.  아홉 난쟁이의 키가 주어진다. 이 중 **일곱 명의 키의 합이 100**이다.

2.  그 일곱 명의 키를 **오름차순으로** 출력한다.

3.  키는 100을 넘지 않는 자연수이고 아홉 명의 키는 모두 다르다.
    답이 여러 가지면 아무거나 출력해도 된다.

4.  **정렬, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
20
7
23
19
10
15
25
8
13
```

#### 실행결과 1

```py
7
8
10
13
19
20
23
```

<br>

### ⌨️ 문제 풀이

1.  아홉 중 일곱을 고르는 경우의 수는 **36가지**뿐이다. 전부 해 봐도 된다.

2.  코드는 `itertools.permutations(arr, 7)` 로 돌면서 합이 100이면
    정렬해 출력하고 바로 멈춘다.

    ```py
    for j in list(permutations(arr, 7)):
        if sum(j) == 100:
            for k in sorted(list(j)):
                print(k)

            break
    ```

3.  순열이라 같은 조합을 순서만 바꿔 여러 번 보게 되지만, 9개짜리 입력이라 문제가 되지 않는다.
    `combinations` 를 쓰면 36번 만에 끝난다.

4.  "일곱 난쟁이를 찾을 수 없는 경우는 없다"고 했으므로 못 찾는 경우를 처리할 필요가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from itertools import permutations

arr = []
for _ in range(9):
    arr.append(int(stdin.readline()))

for j in list(permutations(arr, 7)):
    if sum(j) == 100:
        for k in sorted(list(j)):
            print(k)

        break
```

<br>

### 💾 느낀점

입력 크기가 고정이고 작을 때는 고민보다 전수 탐색이 빠르다.
다만 순열과 조합 중 무엇이 맞는지는 한 번 짚고 넘어가는 게 좋을 것 같다.
