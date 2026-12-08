---
author: ["Jxun-h"]
title: "[BOJ] 9009 피보나치 with Python"
date: "2026-12-08 16:24:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9009" target="_blank">BOJ 9009 피보나치</a>

<br>

### 💡 조건

1.  피보나치 수는 ƒK = ƒK-1 + ƒK-2 이고 ƒ0 = 0, ƒ1 = 1이다.

2.  양의 정수를 **서로 다른 피보나치 수들의 합**으로 나타내는 방법은 여러 가지다.
    그중 **개수가 가장 적은** 조합을 찾는다.

3.  찾은 피보나치 수들을 **증가하는 순서로** 한 줄에 출력한다.

4.  테스트 케이스의 수 T가 먼저 주어지고, 각 n은 1 이상 1,000,000,000 이하이다.

5.  **그리디 알고리즘, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
100
200
12345
1003
```

#### 실행결과 1

```py
3 8 89
1 55 144
1 34 377 987 10946
3 13 987
```

<br>

### ⌨️ 문제 풀이

1.  10억 이하의 피보나치 수를 미리 만들어 `fibo` 에 담아 둔다.
    `fibo[-1] + fibo[-2]` 가 10억을 넘으면 멈추는데, 그래도 45개밖에 되지 않는다.

    ```py
    fibo = [0, 1, 1, 2, 3]
    while 1:
        if fibo[-1] + fibo[-2] > int(1000000000):
            break
        fibo.append(fibo[-1] + fibo[-2])
    ```

2.  **큰 피보나치 수부터 뺄 수 있으면 뺀다.** 이렇게 고르면 개수가 최소가 된다.
    큰 수를 하나 포기하면 그보다 작은 수를 여러 개 써야 하기 때문이다.

    ```py
    for i in range(len(fibo) - 1, 0, -1):
        if data - fibo[i] >= 0:
            data -= fibo[i]
            cnt += 1
            temp.append(fibo[i])
    ```

3.  큰 수부터 담았으니 출력 전에 `temp.sort()` 로 증가하는 순서로 바꾼다.

4.  미리 만들어 둔 표를 테스트 케이스마다 다시 쓰므로, 한 케이스당 45번만 보면 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

fibo = [0, 1, 1, 2, 3]
while 1:
    if fibo[-1] + fibo[-2] > int(1000000000):
        break
    fibo.append(fibo[-1] + fibo[-2])

for tc in range(int(stdin.readline())):
    data = int(stdin.readline())
    answer = [50, []]
    temp = []
    cnt = 0

    for i in range(len(fibo) - 1, 0, -1):
        if data - fibo[i] >= 0:
            data -= fibo[i]
            cnt += 1
            temp.append(fibo[i])

    temp.sort()
    print(*temp)
```

<br>

### 💾 느낀점

큰 것부터 집어넣는 단순한 방식이 최소 개수가 된다는 게 이 문제의 전부였다.
피보나치 수의 표를 바깥에서 한 번만 만들어 두는 구조도 기억해 둘 만했다.
