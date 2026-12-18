---
author: ["Jxun-h"]
title: "[BOJ] 25185 카드 뽑기 with Python"
date: "2026-12-18 10:48:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25185" target="_blank">BOJ 25185 카드 뽑기</a>

<br>

### 💡 조건

1.  숫자(1~9)와 알파벳(`m`, `p`, `s`)이 적힌 카드 4장이 테스트 케이스 **T**개 (1 ≤ T ≤ 100) 주어진다.

2.  ① 알파벳이 같고 숫자가 연속인 3장, ② 알파벳과 숫자가 모두 같은 3장, ③ 두 장씩 짝지어 각각 완전히 같은 쌍 2개 중 **하나라도 만족하면 `:)`**, 아니면 `:(` 를 출력한다.

3.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8
2s 7p 4s 3s
8m 9m 1m 2m
5p 5p 6s 5p
2m 2p 2s 2s
7p 1m 1m 7p
9s 9s 9s 9s
6p 8m 6p 8s
3p 4p 4p 5p
```

#### 실행결과 1

```py
:)
:(
:)
:(
:)
:)
:(
:)
```

<br>

### ⌨️ 문제 풀이

1.  각 카드 문자열을 `(int(숫자), 알파벳)` 튜플로 변환해 `data` 에 담고 오름차순으로 정렬한다.

2.  `check(data)` 에서 세 가지 조건을 순서대로 확인한다.  
    먼저 `combinations(data, 3)` 으로 3장을 뽑아 알파벳이 모두 같고 숫자가 `x, x+1, x+2` 연속이면 `':)'` 를 반환한다.

    ```py
    for temp in combinations(data, 3):
        if (temp[0][1] == temp[1][1] == temp[2][1]) and (temp[0][0] == temp[1][0] - 1 == temp[2][0] - 2):
            return ':)'
    ```

3.  다음으로 `set(data)` 를 돌며 `data.count(d) == 3` 인 카드가 있으면 `':)'` 를 반환한다. (4장이 모두 같은 경우는 아래 두 쌍 조건에서 걸린다.)

4.  마지막으로 인덱스 `{0, 1, 2, 3}` 중 2개를 뽑고 나머지 2개를 차집합으로 나눠 두 쌍이 각각 일치하면 `':)'`, 모두 아니면 `':('` 를 반환한다.

    ```py
    for temp in combinations(data_set, 2):
        t1_a, t1_b = temp
        t2_a, t2_b = (data_set - set(temp))
        if data[t1_a] == data[t1_b] and data[t2_a] == data[t2_b]:
            return ':)'
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin
from itertools import combinations


def check(data):
    for temp in combinations(data, 3):
        if (temp[0][1] == temp[1][1] == temp[2][1]) and (temp[0][0] == temp[1][0] - 1 == temp[2][0] - 2):
            return ':)'

    for d in set(data):
        if data.count(d) == 3:
            return ':)'

    data_set = {0, 1, 2, 3}
    for temp in combinations(data_set, 2):
        t1_a, t1_b = temp
        t2_a, t2_b = (data_set - set(temp))
        if data[t1_a] == data[t1_b] and data[t2_a] == data[t2_b]:
            return ':)'

    return ':('


t = int(stdin.readline())
for _ in range(t):
    temp = stdin.readline().split()
    data = []
    for t1, t2 in temp:
         data.append((int(t1), t2))

    data.sort()

    print(check(data))
```

<br>

### 💾 느낀점

카드가 4장뿐이라 조합을 직접 다 확인해도 경우의 수가 매우 작았다.
3장 연속 조건을 편하게 보려고 `(숫자, 문자)` 로 미리 정렬해 둔 덕분에 `combinations(data, 3)` 만으로 깔끔하게 판별할 수 있었다.
