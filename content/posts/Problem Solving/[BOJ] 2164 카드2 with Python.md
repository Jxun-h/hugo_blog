---
author: ["Jxun-h"]
title: "[BOJ] 2164 카드2 with Python"
date: "2026-12-15 21:45:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "큐", "자료 구조", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2164" target="_blank">BOJ 2164 카드2</a>

<br>

### 💡 조건

1.  카드 N장이 1번부터 순서대로 쌓여 있다.

2.  **맨 위를 버리고, 그다음 맨 위를 맨 아래로** 옮기기를 반복한다.

3.  마지막에 남는 카드를 출력한다.

4.  **큐, 자료구조 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  앞에서 빼고 뒤에 넣는 동작이라 **큐**가 딱 맞는다.

2.  파이썬의 `deque` 는 양 끝에서의 추가·삭제가 빠르다.

    ```py
    q.popleft()
    q.append(q.popleft())
    ```

3.  한 장이 남을 때까지 반복하고, 남은 카드를 출력한다.

4.  리스트로 하면 `pop(0)` 이 앞의 원소를 모두 밀어야 해서 느려진다.
    `deque` 를 쓰는 이유가 그것이다.

5.  규칙을 찾아 수식으로 바로 구할 수도 있지만, 동작을 그대로 옮기는 쪽이 분명하다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n = int(stdin.readline())
q = deque(range(1, n + 1))

while len(q) > 1:
    q.popleft()
    q.append(q.popleft())

print(*q)
```

<br>

### 💾 느낀점

문제의 동작이 큐의 연산과 그대로 대응해서, 자료구조만 고르면 끝나는 문제였다.
`list.pop(0)` 과 `deque.popleft()` 의 차이를 체감하기에 좋은 예이기도 하다.
