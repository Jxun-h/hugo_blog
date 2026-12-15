---
author: ["Jxun-h"]
title: "[BOJ] 1802 종이 접기 with Python"
date: "2026-12-15 21:31:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "재귀", "분할 정복", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1802" target="_blank">BOJ 1802 종이 접기</a>

<br>

### 💡 조건

1.  종이를 반으로 접은 결과가 문자열로 주어진다.

2.  그런 모양이 **실제로 접어서 나올 수 있는지** 판정한다.

3.  가능하면 `YES`, 아니면 `NO` 를 출력한다.

4.  **재귀, 분할 정복 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
0
000
1000110
```

#### 실행결과 1

```py
YES
NO
YES
```

<br>

### ⌨️ 문제 풀이

1.  접는 과정을 거꾸로 따라가며 **단계마다 모순이 없는지** 확인한다.

2.  각 단계에서 **두 칸 떨어진 자리끼리 같은지** 본다.
    같으면 접었을 때 겹치는 부분이 어긋나므로 불가능하다.

    ```py
    for i in range(2, len(todo), 2):
        if todo[i-2] == todo[i]:
            return False
    ```

3.  확인이 끝나면 **홀수 번째 자리만 남겨** 다음 단계로 넘어간다.
    한 번 접으면 길이가 절반이 되는 것을 그렇게 흉내 낸다.

    ```py
    for i in range(1, len(todo), 2):
        nextTodo.append(todo[i])
    ```

4.  길이가 3보다 작아지면 더 볼 것이 없으므로 가능하다고 본다.

5.  길이가 단계마다 절반이 되므로 확인 횟수가 적다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def check(str):
    todo = list(str)

    while len(todo) >= 3:
        for i in range(2, len(todo), 2):
            if todo[i-2] == todo[i]:
                return False

        nextTodo = []
        for i in range(1, len(todo), 2):
            nextTodo.append(todo[i])

        todo = nextTodo

    return True


for _ in range(int(stdin.readline())):
    data = str(stdin.readline().rstrip())

    if check(data):
        print("YES")
    else:
        print("NO")
```

<br>

### 💾 느낀점

접는 과정을 그대로 되짚는 구조라, 한 단계에서 무엇을 확인해야 하는지 알아내는 것이 어려웠다.
길이가 절반씩 줄어든다는 점 덕분에 단계 수가 로그 수준이라 속도는 걱정할 것이 없었다.
