---
author: ["Jxun-h"]
title: "[BOJ] 5717 상근이의 친구들 with Python"
date: "2026-12-15 20:48:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5717" target="_blank">BOJ 5717 상근이의 친구들</a>

<br>

### 💡 조건

1.  남자 친구 수 **M**과 여자 친구 수 **F**가 주어진다.

2.  **친구의 총 수**를 출력한다.

3.  `0 0` 이 나오면 입력이 끝난다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 2
2 3
5 5
1 1
0 0
```

#### 실행결과 1

```py
4
5
10
2
```

<br>

### ⌨️ 문제 풀이

1.  두 수를 더하면 된다.

    ```py
    print(a + b)
    ```

2.  입력 줄 수가 주어지지 않으므로 **종료 조건**으로 멈춘다.

    ```py
    if a == b == 0:
        break
    ```

3.  `a == b == 0` 처럼 이어서 쓰면 두 조건을 한 번에 확인할 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    a, b = map(int, stdin.readline().rstrip().split())
    if a == b == 0:
        break
    else:
        print(a + b)
```

<br>

### 💾 느낀점

덧셈 한 줄에 종료 조건만 붙은 문제라, 입력 형식을 익히는 연습에 가까웠다.
파이썬의 연속 비교는 이런 자리에서 조건을 짧게 만들어 준다.
