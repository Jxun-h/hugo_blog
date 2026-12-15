---
author: ["Jxun-h"]
title: "[BOJ] 2599 짝 정하기 with Python"
date: "2026-12-15 17:52:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2599" target="_blank">BOJ 2599 짝 정하기</a>

<br>

### 💡 조건

1.  세 초등학교(A·B·C) 출신의 남학생 수와 여학생 수가 주어진다. 남녀는 각각 N명이다.

2.  **같은 초등학교 출신끼리는 짝이 될 수 없다.**

3.  모두 짝을 지을 수 있으면 1과 함께 각 조합의 짝 수를 출력하고, 없으면 0을 출력한다.

4.  N은 3 이상 100,000 이하이고, 방법이 여럿이면 아무거나 출력해도 된다.

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6
4 2
1 3
1 1
```

#### 실행결과 1

```py
1
3 1
1 0
1 0
```

<br>

### ⌨️ 문제 풀이

1.  정해야 하는 값은 여섯 개다.
    A남–B여, A남–C여, B남–A여, B남–C여, C남–A여, C남–B여의 짝 수다.

2.  그런데 **하나만 정하면 나머지가 줄줄이 결정된다.**
    A남–B여를 `a` 로 두면, A초등 남학생 수에서 빼 A남–C여가 나오고,
    C초등 여학생 수에서 빼 B남–C여가 나오는 식으로 여섯 개가 모두 채워진다.

    ```py
    d = arr[0][0] - a
    e = arr[2][1] - d
    b = arr[1][0] - e
    c = arr[0][1] - b
    f = arr[2][0] - c
    ```

3.  그래서 `a` 를 0부터 올려 가며 **여섯 값이 모두 0 이상인 경우**를 찾으면 된다.
    하나라도 음수면 짝을 그렇게 지을 수 없다는 뜻이다.

4.  남녀가 각각 N명이므로 다섯 식이 맞으면 나머지 한 조건(B초등 여학생 수)은 저절로 맞는다.
    따로 확인하지 않아도 되는 이유다.

5.  `a` 는 A초등 남학생 수를 넘을 수 없고 N이 100,000 이하이므로
    0부터 100,000까지만 보면 충분하다.

6.  찾으면 바로 출력하고 반복을 끊는다. 끝까지 못 찾으면 0을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(10000000)

n = int(stdin.readline().rstrip())
arr = []
chk = True

for step in range(3):
    arr.append(list(map(int, stdin.readline().rstrip().split())))

for step in range(100000 + 1):
    a = step
    d = arr[0][0] - a
    e = arr[2][1] - d
    b = arr[1][0] - e
    c = arr[0][1] - b
    f = arr[2][0] - c

    if a >= 0 and b >= 0 and c >= 0 and d >= 0 and e >= 0 and f >= 0:
        print(1)
        print(a, d)
        print(b, e)
        print(c, f)
        chk = False
        break

if chk:
    print(0)
```

<br>

### 💾 느낀점

여섯 개를 한꺼번에 정하려니 막막했는데, 하나를 정하면 나머지가 따라온다는 걸 보고 나서 단순해졌다.
조건이 사슬처럼 이어진 문제는 자유로운 값이 몇 개인지부터 세어 보는 게 빠른 길인 것 같다.
