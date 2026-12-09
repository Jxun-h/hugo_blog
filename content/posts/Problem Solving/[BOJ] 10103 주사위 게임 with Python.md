---
author: ["Jxun-h"]
title: "[BOJ] 10103 주사위 게임 with Python"
date: "2026-12-09 10:51:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10103" target="_blank">BOJ 10103 주사위 게임</a>

<br>

### 💡 조건

1.  두 사람의 점수는 모두 **100점**에서 시작한다.

2.  매 라운드 **낮은 숫자가 나온 사람이 상대편 숫자만큼** 점수를 잃는다.

3.  같은 숫자가 나오면 아무도 잃지 않는다.

4.  라운드 수 n은 1 이상 15 이하이고, 주사위는 1 이상 6 이하다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
5 6
6 6
4 3
5 2
```

#### 실행결과 1

```py
94
91
```

<br>

### ⌨️ 문제 풀이

1.  점수를 둘 다 100으로 두고 시작한다.

2.  라운드마다 두 숫자를 비교해 **진 쪽에서 이긴 쪽의 숫자만큼** 뺀다.
    빼는 값이 자기 숫자가 아니라 **상대의 숫자**라는 점이 핵심이다.

    ```py
    elif a > b:
        s -= a
    else:
        c -= b
    ```

3.  같으면 아무 것도 하지 않으므로 `pass` 로 넘어간다.

4.  라운드가 15회 이하라 그대로 따라가면 된다.

5.  마지막에 두 점수를 차례로 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

c, s = 100, 100

for step in range(int(stdin.readline().rstrip())):
    a, b = map(int, stdin.readline().rstrip().split())

    if a == b:
        pass
    elif a > b:
        s -= a
    else:
        c -= b

print(c)
print(s)
```

<br>

### 💾 느낀점

규칙이 짧아서 금방 끝나지만, "누가 얼마를 잃는가"를 한 번 헷갈리면 바로 틀리는 문제였다.
조건을 코드로 옮기기 전에 문장을 한 번 더 읽는 편이 결국 빨랐다.
