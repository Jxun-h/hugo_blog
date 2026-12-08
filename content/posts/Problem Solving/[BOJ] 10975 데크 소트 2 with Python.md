---
author: ["Jxun-h"]
title: "[BOJ] 10975 데크 소트 2 with Python"
date: "2026-12-08 16:28:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "덱", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10975" target="_blank">BOJ 10975 데크 소트 2</a>

<br>

### 💡 조건

1.  N개의 수를 **첫 번째 수부터 순서대로** 데크에 넣는다.
    기존 데크의 맨 앞이나 맨 뒤에 넣거나, 새 데크를 만들어 넣을 수 있다.

2.  모든 수를 넣은 뒤 **데크들을 적절히 이어 붙여 오름차순**이 되어야 한다.

3.  이때 필요한 데크 개수의 최솟값을 출력한다.

4.  N은 50 이하이고, 각 수는 절댓값 1,000 이하의 정수이며 중복되지 않는다.

5.  **그리디 알고리즘, 덱 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6
3
6
0
9
5
4
```

#### 실행결과 1

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  데크를 이어 붙여 정렬된 하나를 만들어야 하므로,
    **한 데크 안의 수들은 정렬했을 때 연속된 구간**이어야 한다. 중간에 구멍이 나면 안 된다.

2.  그래서 정렬한 리스트 `checker` 를 만들어 두고 **순위 차이가 1인지**를 본다.
    데크의 맨 앞보다 작으면서 순위가 바로 앞이면 `appendleft`,
    맨 뒤보다 크면서 순위가 바로 뒤면 `append` 한다.

    ```py
    if queues[j][0] > num:
        if abs(checker.index(queues[j][0]) - checker.index(num)) == 1:
            queues[j].appendleft(num)
            tf = True
            break

    elif queues[j][-1] < num:
        if abs(checker.index(queues[j][-1]) - checker.index(num)) == 1:
            queues[j].append(num)
            tf = True
            break
    ```

3.  어느 데크에도 붙일 수 없으면 `tf` 가 `False` 로 남고, 새 데크를 만들어 그 수를 넣는다.

4.  마지막에 데크의 개수인 `len(queues)` 를 출력한다.

5.  `checker.index()` 를 매번 부르지만 N이 50이라 부담이 없다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n = int(stdin.readline())
nums = [int(stdin.readline()) for _ in range(n)]
checker = list(sorted(nums))
queues = deque()
queues.append(deque())
queues[0].append(nums[0])

for i in range(1, n):
    num = nums[i]
    tf = False

    for j in range(len(queues)):
        if queues[j][0] > num:
            if abs(checker.index(queues[j][0]) - checker.index(num)) == 1:
                queues[j].appendleft(num)
                tf = True
                break

        elif queues[j][-1] < num:
            if abs(checker.index(queues[j][-1]) - checker.index(num)) == 1:
                queues[j].append(num)
                tf = True
                break

    if not tf:
        temp = deque()
        temp.append(num)
        queues.append(temp)


print(len(queues))
```

<br>

### 💾 느낀점

데크를 그대로 흉내 내는 문제처럼 보이지만, 실제로 보는 것은 **정렬했을 때의 순위**였다.
"이어 붙여서 정렬이 되어야 한다"는 조건을 "한 데크는 연속된 구간"으로 바꿔 읽는 게 시작이었다.
