---
author: ["Jxun-h"]
title: "[BOJ] 14913 등차수열에서 항 번호 찾기 with Python"
date: "2026-12-15 19:31:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14913" target="_blank">BOJ 14913 등차수열에서 항 번호 찾기</a>

<br>

### 💡 조건

1.  첫 항 **a**, 공차 **d**인 등차수열이 주어진다. (d ≠ 0)

2.  찾는 수 **k**가 이 수열의 **몇 번째 항**인지 출력한다.

3.  수열에 없으면 `X` 를 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2 9
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
1 4 13
```

#### 실행결과 2

```py
4
```

#### 예제 3

```py
2 2 9
```

#### 실행결과 3

```py
X
```

<br>

### ⌨️ 문제 풀이

1.  첫 항부터 공차를 더해 가며 k와 같아지는 지점을 찾는다.

2.  **지나쳤는지**를 확인해야 반복이 끝난다.
    공차가 양수면 k보다 커진 순간, 음수면 k보다 작아진 순간 더 볼 필요가 없다.

    ```py
    if d > 0:
        if a > k:
            print('X')
    else:
        if a < k:
            print('X')
    ```

3.  공차가 0이면 영원히 끝나지 않는데, 문제에서 **d ≠ 0** 을 보장한다.

4.  `(k - a)` 가 d로 나누어떨어지고 몫이 음이 아니면 항 번호를 바로 구할 수 있다.
    반복 없이 나눗셈 한 번으로 끝낼 수 있는 자리다.

5.  범위가 작아 하나씩 더해 가도 통과한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, d, k = map(int, stdin.readline().split())
n = 1
while 1:
    if a == k:
        print(n)
        break
    else:
        a += d
        n += 1

    if d > 0:
        if a > k:
            print('X')
            break

    else:
        if a < k:
            print('X')
            break
```

<br>

### 💾 느낀점

공차의 부호에 따라 멈추는 조건이 반대가 된다는 점만 챙기면 되는 문제였다.
나눗셈으로 한 번에 구할 수 있는데 반복으로 푼 것은, 부호 조건을 식으로 정리하기 전에 손이 먼저 움직인 탓이다.
