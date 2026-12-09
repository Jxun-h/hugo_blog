---
author: ["Jxun-h"]
title: "[BOJ] 10773 제로 with Python"
date: "2026-12-09 11:07:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "스택", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10773" target="_blank">BOJ 10773 제로</a>

<br>

### 💡 조건

1.  정수를 K번 받아 적는다.

2.  **0이 들어오면 가장 최근에 적은 수를 지운다.**

3.  마지막에 남은 수들의 **합**을 출력한다.

4.  1 ≤ K ≤ 100,000 이고 지울 수 있는 수가 있음이 보장된다.

5.  **구현, 스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
3
0
4
0
```

#### 실행결과 1

```py
0
```

#### 예제 2

```py
10
1
3
5
4
0
0
7
0
0
6
```

#### 실행결과 2

```py
7
```

<br>

### ⌨️ 문제 풀이

1.  "가장 최근 것을 지운다"는 말이 그대로 **스택**이다.
    파이썬 리스트가 `append` 와 `pop` 으로 스택 역할을 한다.

2.  0이 아니면 넣고, 0이면 마지막 것을 꺼낸다.

    ```py
    if x == 0:
        res.pop()
        continue
    res.append(x)
    ```

3.  지울 수 있는 수가 항상 있다고 보장돼 있어 **비어 있는지 확인할 필요가 없다.**

4.  마지막에 리스트에 남은 값을 `sum` 으로 더하면 끝난다.

5.  합만 필요하다면 수를 지울 때 합에서 빼는 방법도 있지만, 그러려면 마지막 값을 따로 기억해야 해서 결국 스택이 필요하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

res = []

for _ in range(int(stdin.readline())):
    x = int(stdin.readline())
    if x == 0:
        res.pop()
        continue
    res.append(x)

print(sum(res))
```

<br>

### 💾 느낀점

문제 설명의 "가장 최근"이라는 말 하나로 자료구조가 정해지는 문제였다.
보장 조건 덕분에 빈 스택 처리를 생략할 수 있었는데, 그런 조건을 먼저 확인하면 쓸데없는 분기를 줄일 수 있다.
