---
author: ["Jxun-h"]
title: "[BOJ] 2506 점수계산 with Python"
date: "2026-12-15 17:45:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2506" target="_blank">BOJ 2506 점수계산</a>

<br>

### 💡 조건

1.  OX 문제의 채점 결과가 0과 1로 주어진다.

2.  연속으로 맞힌 경우 **첫 문제는 1점, 두 번째는 2점, K번째는 K점**이고 틀리면 0점이다.

3.  총점을 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
1 0 1 1 1 0 0 1 1 0
```

#### 실행결과 1

```py
10
```

<br>

### ⌨️ 문제 풀이

1.  지금 줄 점수를 담는 변수 `g` 를 하나 두고 **앞에서부터 한 번만** 훑으면 된다.

2.  맞혔으면 `g` 점을 더하고 `g` 를 1 늘린다.
    틀렸으면 연속이 끊긴 것이므로 `g` 를 1로 되돌린다.

    ```py
    if arr[step] == 1:
        result += g
        g += 1
    else:
        g = 1
    ```

3.  연속 구간의 길이를 따로 세어 두었다가 나중에 더할 수도 있지만,
    훑으면서 바로 더하는 쪽이 코드가 짧다.

4.  `g` 의 시작값이 1이어야 첫 정답이 1점으로 계산된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
arr = list(map(int, stdin.readline().rstrip().split()))
g, result = 1, 0

for step in range(n):
    if arr[step] == 1:
        result += g
        g += 1
    else:
        g = 1

print(result)
```

<br>

### 💾 느낀점

연속으로 맞힌 개수를 따로 세려다가, 다음에 줄 점수만 들고 다니면 된다는 걸 알고 단순해졌다.
틀렸을 때 0이 아니라 1로 되돌려야 한다는 점만 조심하면 한 번 훑기로 끝난다.
