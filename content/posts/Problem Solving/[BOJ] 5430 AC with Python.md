---
author: ["Jxun-h"]
title: "[BOJ] 5430 AC with Python"
date: "2026-12-09 10:12:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "덱", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5430" target="_blank">BOJ 5430 AC</a>

<br>

### 💡 조건

1.  함수 `R` 은 배열을 **뒤집고**, `D` 는 **첫 번째 수를 버린다.**

2.  빈 배열에 `D` 를 쓰면 **에러**다.

3.  함수는 `RDD` 처럼 이어서 주어지고, 앞에서부터 차례로 수행한다.

4.  p의 길이는 최대 100,000, 배열의 크기 n도 최대 100,000이며
    전체 테스트 케이스의 합은 70만을 넘지 않는다.

5.  결과 배열을 `[x1,...,xn]` 형태로 출력하고, 에러면 `error` 를 출력한다.

6.  **문자열, 덱 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
RDD
4
[1,2,3,4]
DD
1
[42]
RRD
6
[1,1,2,3,5,8]
D
0
[]
```

#### 실행결과 1

```py
[2,1]
error
[1,2,3,5,8]
error
```

<br>

### ⌨️ 문제 풀이

1.  `R` 을 만날 때마다 배열을 실제로 뒤집으면 길이에 비례하는 비용이 계속 쌓인다.
    그래서 **뒤집혔는지 여부만 `reverse` 에 기록**해 두고, 버릴 때 어느 쪽에서 버릴지로 바꾼다.

    ```py
    reverse = False if reverse else True
    ```

2.  뒤집힌 상태면 앞이 곧 뒤이므로 `pop()`, 아니면 `popleft()` 다.
    양쪽에서 빼야 하므로 자료구조는 `deque` 를 쓴다.

3.  `D` 도 바로 지우지 않고 **`pop_cnt` 에 세어만 둔다.**
    방향이 바뀌는 `R` 을 만나거나 명령이 다 끝났을 때 한꺼번에 지운다.

    ```py
    if 0 < pop_cnt < len(q):
        for k in range(pop_cnt):
            if reverse:
                q.pop()
            else:
                q.popleft()
            pop_cnt -= 1
    ```

4.  버려야 할 개수가 남은 원소 수보다 많으면 빈 배열에서 `D` 를 쓴 것이므로 `status` 에 `error` 를 적는다.

5.  입력 배열은 `[1,2,3]` 형태로 오므로 양 끝의 대괄호를 떼고 쉼표로 나눈다.

    ```py
    num = list(map(int, stdin.readline()[1:-2].split(',')))
    ```

6.  n이 0이면 숫자가 없으므로 따로 받아 넘긴다.

7.  출력할 때 비로소 `reverse` 를 반영한다.
    뒤집힌 상태면 거꾸로 이어 붙이고, 아니면 그대로 이어 붙인다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

for _ in range(int(stdin.readline())):
    command = stdin.readline().rstrip()
    n = int(stdin.readline())
    q = deque()

    if n > 0:
        num = list(map(int, stdin.readline()[1:-2].split(',')))
        q.extend(num)
    else:
        num = stdin.readline()[1:-2]

    reverse = False
    pop_cnt, status = 0, ''

    for c in command:
        if c == 'R':
            if 0 < pop_cnt < len(q):
                for k in range(pop_cnt):
                    if reverse:
                        q.pop()
                    else:
                        q.popleft()
                    pop_cnt -= 1

            elif pop_cnt > len(q):
                status = 'error'

            reverse = False if reverse else True
            continue

        if q:
            if c == 'D':
                pop_cnt += 1
            else:
                reverse = False if reverse else True
                continue
        else:
            if c == 'D':
                status = 'error'
                break
            else:
                reverse = False if reverse else True
                continue

    if pop_cnt > 0:
        if 0 < pop_cnt <= len(q):
            for k in range(pop_cnt):
                if reverse:
                    q.pop()
                else:
                    q.popleft()
                pop_cnt -= 1

        elif pop_cnt > len(q):
            status = 'error'

    if status == 'error':
        print(status)
    else:
        if reverse:
            print('['+','.join(map(str, list(q)[::-1]))+']')
        else:
            print('['+','.join(map(str, q))+']')
```

<br>

### 💾 느낀점

뒤집기를 실제로 하지 않고 **어느 쪽 끝을 볼지**로 바꾸는 발상이 이 문제의 전부였다.
버리는 것까지 모아 두었다가 한 번에 처리하니 명령이 아무리 길어도 배열을 몇 번만 건드리게 된다.
