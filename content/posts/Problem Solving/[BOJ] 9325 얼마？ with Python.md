---
author: ["Jxun-h"]
title: "[BOJ] 9325 얼마？ with Python"
date: "2026-12-15 21:05:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9325" target="_blank">BOJ 9325 얼마?</a>

<br>

### 💡 조건

1.  자동차 기본 가격 **s**와 옵션 목록이 주어진다.

2.  옵션마다 **개수 q**와 **가격 p**가 주어진다.

3.  **총 구매 금액**을 출력한다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
10000
2
1 2000
3 400
50000
0
```

#### 실행결과 1

```py
13200
50000
```

<br>

### ⌨️ 문제 풀이

1.  옵션 하나의 금액은 `개수 × 가격` 이다.

2.  기본 가격에서 시작해 옵션 금액을 모두 더한다.

    ```py
    s += (q * p)
    ```

3.  옵션이 0개일 수도 있는데, 그러면 반복이 돌지 않아 기본 가격이 그대로 나온다.

4.  테스트 케이스마다 입력 줄 수가 달라지므로 n을 읽어 그만큼 반복한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

t = int(stdin.readline().rstrip())

for step in range(t):
    s = int(stdin.readline().rstrip())
    n = int(stdin.readline().rstrip())

    for step2 in range(n):
        q, p = map(int, stdin.readline().rstrip().split())
        s += (q * p)

    print(s)
```

<br>

### 💾 느낀점

곱해서 더하는 것이 전부인데, 옵션 개수가 0일 수 있다는 점만 확인하면 됐다.
입력 형식이 중첩돼 있어 몇 줄을 읽어야 하는지 먼저 정리하는 것이 중요했다.
