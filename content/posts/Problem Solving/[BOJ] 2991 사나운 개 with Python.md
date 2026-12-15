---
author: ["Jxun-h"]
title: "[BOJ] 2991 사나운 개 with Python"
date: "2026-12-15 20:30:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2991" target="_blank">BOJ 2991 사나운 개</a>

<br>

### 💡 조건

1.  개 한 마리는 **A분 공격, B분 휴식**을 반복하고, 다른 한 마리는 **C분 공격, D분 휴식**을 반복한다.

2.  세 사람의 도착 시각이 주어질 때, 각자 **몇 마리에게 공격받는지** 출력한다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 2 3 3
1 3 4
```

#### 실행결과 1

```py
2
1
0
```

#### 예제 2

```py
2 3 4 5
4 9 5
```

#### 실행결과 2

```py
1
0
0
```

<br>

### ⌨️ 문제 풀이

1.  개의 상태는 **주기적으로 반복**되므로, 도착 시각을 주기로 나눈 나머지로 판단할 수 있다.

2.  제출한 코드는 그 대신 **시간표를 직접 만들어** 두었다.
    공격이면 True, 휴식이면 False를 주기만큼 이어 붙인다.

    ```py
    fd.extend([True] * a)
    fd.extend([False] * b)
    ```

3.  도착 시각을 인덱스로 써서 두 개의 상태를 확인하고 공격 수를 센다.
    시각은 1분부터 세므로 인덱스는 1을 뺀다.

4.  나머지로 판단하려면 `(t - 1) % (A + B) < A` 인지 보면 된다.
    시간표를 만들지 않아도 되므로 메모리를 쓰지 않는다.

5.  시간표 길이를 도착 시각보다 넉넉하게 만들어야 인덱스가 넘치지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b, c, d = map(int, stdin.readline().split())
p, m, n = map(int, stdin.readline().split())

fd = []
sd = []

for step in range(max(p, m, n) // min([a, b, c, d])):
    fd.extend([True] * a)
    fd.extend([False] * b)

    sd.extend([True] * c)
    sd.extend([False] * d)

for step in [p, m, n]:
    result = 0
    if fd[step-1]:
        result += 1
    if sd[step-1]:
        result += 1

    print(result)
```

<br>

### 💾 느낀점

주기적인 상태를 나머지 연산으로 푸는 대신 표를 만들어 둔 풀이라, 생각할 것이 적은 대신 메모리를 쓴다.
세 사람 모두 같은 표를 보면 되므로 표를 한 번만 만든다는 점은 잘 맞았다.
