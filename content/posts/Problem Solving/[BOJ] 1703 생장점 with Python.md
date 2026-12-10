---
author: ["Jxun-h"]
title: "[BOJ] 1703 생장점 with Python"
date: "2026-12-10 09:52:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1703" target="_blank">BOJ 1703 생장점</a>

<br>

### 💡 조건

1.  각 줄은 나무의 나이 a로 시작하고, 뒤에 **2a개의 정수**가 주어진다. (1 ≤ a ≤ 20)

2.  2a개의 정수는 **level마다 splitting factor와 가지친 가지의 수**가 번갈아 나열된 것이다.

3.  나무에 달린 **잎의 수**를 줄마다 출력한다.

4.  `0` 한 줄이 들어오면 입력이 끝난다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 3 0
2 3 0 2 0
3 3 0 2 0 2 0
3 3 0 2 1 2 3
2 4 1 3 4
4 5 0 5 1 5 2 5 101
0
```

#### 실행결과 1

```py
3
6
12
7
5
489
```

<br>

### ⌨️ 문제 풀이

1.  잎 하나에서 시작해, 단계마다 **갈라진 수를 곱하고 쳐낸 수를 뺀다.**

2.  입력이 `factor`, `잘린 가지 수` 순으로 번갈아 나오므로 **위치의 홀짝**으로 갈랐다.

    ```py
    for x in range(1, len(arr)):
        if x % 2 == 0:
            g -= arr[x]
        else:
            g *= arr[x]
    ```

3.  첫 값은 나이라 건너뛰고 두 번째부터 본다. 홀수 자리가 갈라지는 수, 짝수 자리가 쳐낸 수다.

4.  곱한 뒤 빼는 순서를 지켜야 한다. 한 단계가 끝나야 다음 단계의 갈라짐이 일어나기 때문이다.

5.  나이가 20까지이고 결과가 32비트 정수를 넘지 않는다고 했으므로 그대로 계산하면 된다.

6.  첫 값이 0이면 입력이 끝난 것이므로 반복을 멈춘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while True:
    arr = list(map(int, stdin.readline().split()))
    g = 1
    if arr[0] == 0:
        break

    for x in range(1, len(arr)):
        if x % 2 == 0:
            g -= arr[x]
        else:
            g *= arr[x]
    print(g)
```

<br>

### 💾 느낀점

한 줄에 여러 단계의 정보가 번갈아 들어 있어서, 위치의 홀짝으로 역할을 가르는 것이 깔끔했다.
곱하고 빼는 순서가 곧 나무가 자라는 순서라는 점만 지키면 되는 문제였다.
