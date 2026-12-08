---
author: ["Jxun-h"]
title: "[BOJ] 15729 방탈출 with Python"
date: "2026-12-08 19:34:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15729" target="_blank">BOJ 15729 방탈출</a>

<br>

### 💡 조건

1.  N개의 버튼이 일렬로 놓여 있고 처음에는 전부 꺼져 있다.

2.  버튼을 누르면 **그 버튼과 오른쪽 두 개**가 함께 눌린다(켜져 있으면 꺼지고, 꺼져 있으면 켜진다).

3.  쪽지에 적힌 0과 1의 상태를 만들기 위한 **최소 누름 횟수**를 출력한다.

4.  N은 1,000,000 이하이다.

5.  **그리디 알고리즘 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
0 0 1 0 0 1 0
```

#### 실행결과 1

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  맨 왼쪽 버튼의 상태를 바꿀 수 있는 것은 **그 버튼을 누르는 것뿐**이다.
    오른쪽 버튼을 눌러도 왼쪽에는 영향이 없기 때문이다.

2.  그래서 **왼쪽부터 차례로 맞춰 나가면 선택의 여지가 없다.**
    i번째가 목표와 다르면 i번째를 누르는 수밖에 없다.

    ```py
    if base[i] != state[i]:
        for j in range(3):
            if i + j >= n:
                break
            else:
                state[i + j] = 1 if state[i + j] == 0 else 0
        cnt += 1
    ```

3.  누르면 `i`, `i+1`, `i+2` 세 칸이 뒤집힌다. 끝 두 칸은 범위를 벗어나므로 `break` 한다.

4.  왼쪽에서 오른쪽으로 한 번만 훑으면 끝난다.
    N이 100만인 입력도 0.4초 안쪽이었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
base = list(map(int, stdin.readline().split()))
state = [0 for _ in range(n)]
cnt = 0

for i in range(n):
    if base[i] != state[i]:
        for j in range(3):
            if i + j >= n:
                break
            else:
                state[i + j] = 1 if state[i + j] == 0 else 0
        cnt += 1

print(cnt)
```

<br>

### 💾 느낀점

선택의 여지가 없다는 것을 확인하고 나니 그대로 옮겨 적기만 하면 되는 문제였다.
"왼쪽 끝은 자기 자신만 바꿀 수 있다"가 모든 걸 정해 주는 구조였다.
