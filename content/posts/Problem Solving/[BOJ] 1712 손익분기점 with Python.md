---
author: ["Jxun-h"]
title: "[BOJ] 1712 손익분기점 with Python"
date: "2026-12-15 19:58:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1712" target="_blank">BOJ 1712 손익분기점</a>

<br>

### 💡 조건

1.  고정 비용 **A**, 한 대당 가변 비용 **B**, 판매 가격 **C**가 주어진다.

2.  **총 수입이 총 비용보다 많아지는 최초 지점**(손익분기점)의 판매 대수를 출력한다.

3.  손익분기점이 존재하지 않으면 **-1** 을 출력한다.

4.  A, B, C는 21억 이하의 자연수다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1000 70 170
```

#### 실행결과 1

```py
11
```

#### 예제 2

```py
3 2 1
```

#### 실행결과 2

```py
-1
```

#### 예제 3

```py
2100000000 9 10
```

#### 실행결과 3

```py
2100000001
```

<br>

### ⌨️ 문제 풀이

1.  n대를 팔면 수입은 `C × n`, 비용은 `A + B × n` 이다.
    이익이 나려면 `C × n > A + B × n`, 즉 **n × (C - B) > A** 여야 한다.

2.  **C가 B 이하면** 아무리 많이 팔아도 이익이 나지 않으므로 -1이다.

    ```py
    if int(B) >= int(C):
        print(-1)
    ```

3.  그렇지 않으면 `n > A / (C - B)` 를 만족하는 **가장 작은 정수**가 답이다.
    나눈 몫에 1을 더하면 된다.

    ```py
    sonic_price = int(A) / (int(C) - int(B))
    print(int(sonic_price) + 1)
    ```

4.  "이상"이 아니라 **"초과"** 이므로, 나누어떨어질 때도 1을 더해야 한다.

5.  A가 21억이라 나눗셈 결과가 커지는데, 실수로 나눈 뒤 `int` 로 버림해도 범위 안에서는 값이 유지된다.
    `A // (C - B) + 1` 로 정수 연산만 쓰면 더 안전하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
ipt = stdin.readline
A, B, C = ipt().rstrip().split()

if int(B) >= int(C):
    print(-1)
else:
    sonic_price = int(A) / (int(C) - int(B))
    print(int(sonic_price) + 1)
```

<br>

### 💾 느낀점

부등호가 "초과"라서 나누어떨어지는 경우에도 1을 더해야 한다는 점이 이 문제의 전부였다.
실수 나눗셈을 거친 부분은 입력이 더 커지면 위험해질 수 있어, 정수 나눗셈으로 두는 편이 낫다.
