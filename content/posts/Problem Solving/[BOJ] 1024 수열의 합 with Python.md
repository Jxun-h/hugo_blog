---
author: ["Jxun-h"]
title: "[BOJ] 1024 수열의 합 with Python"
date: "2026-12-15 19:00:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1024" target="_blank">BOJ 1024 수열의 합</a>

<br>

### 💡 조건

1.  **합이 N이면서 길이가 적어도 L인**, 연속된 음이 아닌 정수 리스트를 구한다.

2.  그런 리스트 중 **가장 짧은 것**을 출력한다.

3.  길이가 100을 넘거나 그런 수열이 없으면 **-1** 을 출력한다.

4.  N은 10억 이하, L은 2 이상 100 이하다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
18 2
```

#### 실행결과 1

```py
5 6 7 
```

#### 예제 2

```py
18 4
```

#### 실행결과 2

```py
3 4 5 6 
```

#### 예제 3

```py
18 5
```

#### 실행결과 3

```py
-1
```

#### 예제 4

```py
45 10
```

#### 실행결과 4

```py
0 1 2 3 4 5 6 7 8 9 
```

<br>

### ⌨️ 문제 풀이

1.  시작값 s에서 길이 l인 연속된 수의 합은 **l × s + l(l-1)/2** 다.
    길이를 고정하면 시작값 하나로 합이 정해진다.

2.  그래서 길이를 L부터 하나씩 늘리면서, 그 길이로 합 N을 만들 수 있는지 확인한다.

3.  길이가 정해지면 시작값을 0부터 올려 가며 맞추는데,
    모자란 양을 길이로 나눠 **한 번에 옮긴다.**

    ```py
    k = (n - temp) // l
    temp += k * l
    start += k
    ```

4.  남은 차이가 길이보다 작으면 그 길이로는 맞출 수 없다.
    그때는 길이를 하나 늘려 다시 시작한다.

5.  길이가 100을 넘으면 답이 없는 것으로 보고 -1을 출력한다.

6.  길이마다 `(N - l(l-1)/2)` 가 l로 나누어떨어지는지 확인하는 방식으로 쓰면
    반복 없이 바로 판정할 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, l = map(int, stdin.readline().split())
start = 0
temp = ((l + 1) * l) // 2 - l

while 1:
    if l > 100:
        print(-1)
        break

    if temp == n:
        for i in range(start, start + l):
            print(i, end=' ')
        break
    elif temp > n:
        l += 1
        temp = ((l + 1) * l) // 2 - l
        start = 0

    else:
        k = (n - temp) // l
        temp += k * l
        start += k
        if k == 0 and temp != n:
            temp += l
```

<br>

### 💾 느낀점

연속된 수의 합이라는 조건을 식으로 바꾸면 길이 하나당 확인할 것이 한 가지로 줄어든다.
시작값을 한 칸씩 올리지 않고 나눗셈으로 한 번에 옮긴 부분이 이 코드에서 가장 쓸모 있었던 생각이다.
