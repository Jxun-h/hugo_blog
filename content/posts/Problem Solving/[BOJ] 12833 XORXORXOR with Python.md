---
author: ["Jxun-h"]
title: "[BOJ] 12833 XORXORXOR with Python"
date: "2026-12-15 19:16:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "비트마스킹", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12833" target="_blank">BOJ 12833 XORXORXOR</a>

<br>

### 💡 조건

1.  세 수 A, B, C가 주어진다.

2.  A에 **B를 XOR 하는 연산을 C번** 반복한 결과를 출력한다.

3.  A, B, C는 10억 이하다.

4.  **수학, 비트마스킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
13 3 1
```

#### 실행결과 1

```py
14
```

<br>

### ⌨️ 문제 풀이

1.  같은 값을 두 번 XOR 하면 **원래대로 돌아온다.**
    `(A XOR B) XOR B = A` 이기 때문이다.

2.  그래서 C가 짝수면 A 그대로이고, 홀수면 한 번만 한 것과 같다.

    ```py
    if c % 2 == 0:
        print(a)
    else:
        print(a ^ b)
    ```

3.  C가 10억까지 가지만 **반복할 필요가 전혀 없다.**
    실제로 돌리면 시간이 모자란다.

4.  XOR이 자기 자신을 상쇄한다는 성질은 여러 문제에서 쓰인다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b, c = map(int, stdin.readline().rstrip().split())

if c % 2 == 0:
    print(a)
else:
    print(a ^ b)
```

<br>

### 💾 느낀점

반복 횟수가 크게 주어진 문제는 대개 반복하지 말라는 뜻이라는 걸 다시 확인했다.
XOR을 두 번 하면 되돌아온다는 성질 하나로 10억 번이 두 경우로 줄어드는 것이 깔끔했다.
