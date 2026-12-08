---
author: ["Jxun-h"]
title: "[BOJ] 20115 에너지 드링크 with Python"
date: "2026-12-08 19:47:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20115" target="_blank">BOJ 20115 에너지 드링크</a>

<br>

### 💡 조건

1.  에너지 드링크 두 개를 골라 **한쪽을 다른 쪽에 붓는다.**
    이때 붓는 쪽은 원래 양의 **절반만** 들어가고 나머지는 흘린다.

2.  하나만 남을 때까지 반복했을 때 만들 수 있는 **최대 양**을 출력한다.

3.  N은 2 이상 100,000 이하이고 각 양은 10^9 이하이다. 오차는 10^-5 까지 허용한다.

4.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
3 2 10 9 6
```

#### 실행결과 1

```py
20
```

#### 예제 2

```py
10
100 9 77 65 39 27 45 1 80 495
```

#### 실행결과 2

```py
716.5
```

<br>

### ⌨️ 문제 풀이

1.  어떤 순서로 합치든 **끝까지 그릇 역할을 한 하나만 온전히** 남고 나머지는 절반이 된다.
    중간에 합쳐 둔 것을 다시 부으면 그 안의 내용물이 **또 반으로** 줄기 때문에 손해다.

2.  그러니 **가장 큰 것을 그릇으로 삼고** 나머지를 전부 거기에 부으면 된다.
    답은 `최댓값 + 나머지의 합 / 2` 이다.

3.  코드는 정렬한 뒤 가장 큰 값을 `temp` 에 올려 두고, 남은 것을 하나씩 꺼내
    두 선택지를 비교해 큰 쪽을 택한다. 그릇이 항상 더 크므로 결과적으로 `temp + x / 2` 가 선택된다.

    ```py
    if temp[-1] / 2 + stack[0] > temp[-1] + stack[0] / 2:
        data = temp[-1] / 2 + stack[0]
    else:
        data = temp[-1] + stack[0] / 2
    ```

4.  다만 `stack.pop(0)` 은 **리스트 맨 앞에서 빼는 연산**이라 매번 뒤의 원소를 전부 당긴다.
    N이 10만인 입력을 넣어 보니 6.9초가 걸렸다.
    같은 역할을 하는 `collections.deque` 의 `popleft()` 로 바꾸면 선형 시간으로 끝난다.

5.  출력은 10으로 나누어떨어질 때만 정수로 찍고, 아니면 소수 그대로 둔다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
stack = list(map(int, stdin.readline().split()))
stack.sort()
temp = []

while stack:
    if not temp:
        temp.append(stack.pop())

    if temp[-1] / 2 + stack[0] > temp[-1] + stack[0] / 2:
        data = temp[-1] / 2 + stack[0]
    else:
        data = temp[-1] + stack[0] / 2

    temp.pop()
    stack.pop(0)
    temp.append(data)

ans = temp[0]
print(int(ans) if ans % 10 == 0 else ans)
```

<br>

### 💾 느낀점

"한 번만 반으로 줄이고 끝내라"가 이 문제의 전부였다.
다만 앞에서 빼는 연산을 아무렇지 않게 쓴 탓에 큰 입력에서 느려졌는데, 자료구조 선택이 바로 시간으로 돌아온다는 걸 다시 봤다.
