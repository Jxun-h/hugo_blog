---
author: ["Jxun-h"]
title: "[BOJ] 1966 프린터 큐 with Python"
date: "2026-12-10 10:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "큐", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1966" target="_blank">BOJ 1966 프린터 큐</a>

<br>

### 💡 조건

1.  큐에 쌓인 문서마다 **중요도**가 있다.

2.  맨 앞 문서보다 **중요도가 높은 문서가 뒤에 하나라도 있으면** 맨 뒤로 보내고, 없으면 인쇄한다.

3.  궁금한 문서의 위치가 주어질 때, 그 문서가 **몇 번째로 인쇄되는지** 출력한다.

4.  **구현, 큐 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1 0
5
4 2
1 2 3 4
6 0
1 1 9 1 1 1
```

#### 실행결과 1

```py
1
2
5
```

<br>

### ⌨️ 문제 풀이

1.  문서를 큐에 넣되, **원래 위치 번호를 함께** 넣어야 어느 문서인지 추적할 수 있다.

    ```py
    for i in range(a):
        q.append((i, data[i]))
    ```

2.  맨 앞을 꺼내 **남은 것 중 최대 중요도**와 비교한다. 더 작으면 뒤로 보내고, 아니면 인쇄한다.

3.  인쇄할 때마다 순서를 세고, 큐에 남은 것들의 최대 중요도를 다시 구한다.

    ```py
    if q:
        max_im = max([x[1] for x in q])
    ```

4.  최대값을 매번 다시 구하지만 문서 수가 100 이하라 부담이 없다.

5.  찾던 번호를 인쇄하는 순간 그 순서를 출력하고 끝낸다.

6.  최대 중요도를 미리 들고 다니면서 비교하는 방식이라, 뒤로 보낼지 말지를 한 번의 비교로 정할 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque


for _ in range(int(stdin.readline())):
    q = deque()
    a, b = map(int, stdin.readline().split())
    data = list(map(int, stdin.readline().split()))
    for i in range(a):
        q.append((i, data[i]))

    max_im = max(data)
    res = 0
    while 1:
        document_num, im = q.popleft()
        if max_im > im:
            q.append((document_num, im))
        else:
            res += 1
            if q:
                max_im = max([x[1] for x in q])
            if document_num == b:
                print(res)
                break
```

<br>

### 💾 느낀점

큐를 그대로 흉내 내는 문제인데, 문서의 원래 번호를 함께 들고 다니는 것이 핵심이었다.
남은 문서의 최대 중요도만 알면 되므로, 전체를 다시 훑는 비용이 작은 범위에서는 그대로 두어도 괜찮았다.
