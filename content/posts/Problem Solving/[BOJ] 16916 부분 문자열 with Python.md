---
author: ["Jxun-h"]
title: "[BOJ] 16916 부분 문자열 with Python"
date: "2026-12-09 10:38:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "KMP", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16916" target="_blank">BOJ 16916 부분 문자열</a>

<br>

### 💡 조건

1.  문자열 S와 P가 주어진다.

2.  **P가 S의 부분 문자열인지** 판단해 맞으면 1, 아니면 0을 출력한다.

3.  부분 문자열은 **연속된 일부**를 뜻한다.

4.  두 문자열의 길이는 **100만**을 넘지 않고 소문자로만 이루어진다.

5.  **문자열, KMP 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
baekjoon
aek
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
baekjoon
bak
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
baekjoon
joo
```

#### 실행결과 3

```py
1
```

#### 예제 4

```py
baekjoon
oone
```

#### 실행결과 4

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  길이가 100만이라 모든 위치에서 하나씩 맞춰 보면 최악의 경우 너무 느리다.
    그래서 **KMP** 로 푼다.

2.  먼저 패턴 P에 대해 **실패 함수** `pi` 를 만든다.
    `pi[i]` 는 P의 0..i 구간에서 **접두사와 접미사가 일치하는 최대 길이**다.

    ```py
    while j > 0 and p[i] != p[j]:
        j = arr[j - 1]
    if p[i] == p[j]:
        j += 1
        arr[i] = j
    ```

3.  이 값을 알아 두면 비교가 어긋났을 때 **처음으로 되돌아가지 않아도 된다.**
    이미 맞춰 본 만큼을 건너뛰고 `pi[j-1]` 자리에서 이어 간다.

4.  본문 S를 훑는 부분도 같은 구조다.
    어긋나면 `j` 를 뒤로 물리고, 맞으면 한 칸 전진한다.

    ```py
    while j > 0 and s[i] != p[j]:
        j = pi[j-1]
    ```

5.  `j` 가 패턴의 마지막 인덱스에 닿으면 전부 맞은 것이므로 1을 돌려주고 끝낸다.

    ```py
    if j == m -1:
        return 1
    ```

6.  끝까지 못 찾으면 0을 돌려준다.
    S와 P를 각각 한 번씩만 훑으므로 길이의 합에 비례하는 시간에 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def get_pi(arr, p):
    j = 0
    for i in range(1, len(p)):
        while j > 0 and p[i] != p[j]:
            j = arr[j - 1]
        if p[i] == p[j]:
            j += 1
            arr[i] = j
    return arr


def solution(s, p):
    n, m = len(s), len(p)
    pi = get_pi([0 for _ in range(m)], p)
    j = 0
    for i in range(n):
        while j > 0 and s[i] != p[j]:
            j = pi[j-1]
        if s[i] == p[j]:
            if j == m -1:
                return 1
            else:
                j += 1
    return 0


s, p = stdin.readline().rstrip(), stdin.readline().rstrip()
print(solution(s, p))
```

<br>

### 💾 느낀점

`in` 연산자 한 줄로도 통과할 수 있는 문제지만, KMP 를 직접 써 보려고 전부 구현했다.
실패 함수를 만드는 반복문과 본문을 훑는 반복문이 거의 같은 모양이라, 한쪽을 이해하면 나머지는 그대로 따라온다는 점이 좋았다.
