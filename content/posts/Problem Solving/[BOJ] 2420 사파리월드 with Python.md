---
author: ["Jxun-h"]
title: "[BOJ] 2420 사파리월드 with Python"
date: "2026-12-15 17:20:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2420" target="_blank">BOJ 2420 사파리월드</a>

<br>

### 💡 조건

1.  두 서브도메인의 유명도 N, M이 주어진다.

2.  두 유명도의 **차이 |N - M|** 을 출력한다.

3.  N, M은 -2,000,000,000 이상 2,000,000,000 이하의 정수이다.

4.  **구현, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
-2 5
```

#### 실행결과 1

```py
7
```

<br>

### ⌨️ 문제 풀이

1.  문제 설명은 길지만 요구하는 것은 **두 수의 차의 절댓값** 하나다.

2.  `abs(n - m)` 한 줄이면 끝난다.

    ```py
    print(abs(n - m))
    ```

3.  입력 범위가 ±20억이라 두 수의 차가 40억까지 커진다.
    C나 자바였다면 `int` 범위를 넘기므로 `long` 을 써야 하지만,
    **파이썬 정수는 자릿수 제한이 없어** 그대로 두면 된다.

4.  입력이 한 줄이라 `stdin.readline()` 으로 받아 `split()` 으로 나눴다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())

print(abs(n - m))
```

<br>

### 💾 느낀점

범위가 넓은 문제를 보면 오버플로를 먼저 떠올리게 되는데, 파이썬에서는 그 걱정이 없다.
대신 다른 언어로 옮길 때 그 부분이 그대로 함정이 된다는 걸 기억해 둬야겠다.
