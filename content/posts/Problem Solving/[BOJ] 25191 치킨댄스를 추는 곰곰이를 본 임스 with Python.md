---
author: ["Jxun-h"]
title: "[BOJ] 25191 치킨댄스를 추는 곰곰이를 본 임스 with Python"
date: "2026-12-18 10:57:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25191" target="_blank">BOJ 25191 치킨댄스를 추는 곰곰이를 본 임스</a>

<br>

### 💡 조건

1.  치킨집에 있는 치킨 수 **N**과 집에 있는 콜라 **A개**, 맥주 **B개**가 주어진다.

2.  치킨 1마리를 먹으려면 콜라 2개 또는 맥주 1개가 필요하며, 치킨집의 재고 **N**마리를 넘길 수 없다.

3.  시켜 먹을 수 있는 치킨의 최대 마리 수를 출력한다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
4 2
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
3
4 2
```

#### 실행결과 2

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  음료 기준으로 먹을 수 있는 치킨 수는 콜라로 `a // 2` 마리, 맥주로 `b` 마리이므로 합쳐서 `a // 2 + b` 마리다.

2.  치킨집 재고 `n` 을 넘길 수 없으므로 둘 중 작은 값 `min(a // 2 + b, n)` 을 출력한다.

    ```py
    n = int(stdin.readline())
    a, b = map(int, stdin.readline().split())
    print(min(a // 2 + b, n))
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
a, b = map(int, stdin.readline().split())
print(min(a // 2 + b, n))
```

<br>

### 💾 느낀점

음료로 감당 가능한 마리 수와 치킨집 재고 N 중 작은 쪽을 고르면 되는 간단한 문제였다.
콜라는 2개당 1마리이므로 정수 나눗셈 `a // 2` 를 쓰는 것만 챙기면 끝난다.
