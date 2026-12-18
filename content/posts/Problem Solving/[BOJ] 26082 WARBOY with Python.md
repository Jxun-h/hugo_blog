---
author: ["Jxun-h"]
title: "[BOJ] 26082 WARBOY with Python"
date: "2026-12-18 11:10:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/26082" target="_blank">BOJ 26082 WARBOY</a>

<br>

### 💡 조건

1.  경쟁사 제품의 가격 **A**, 성능 **B**, WARBOY의 가격 **C**가 주어진다. (B는 항상 A의 배수)

2.  WARBOY의 가격 대비 성능(성능 / 가격)이 경쟁사 제품의 **3배**일 때, WARBOY의 성능을 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 100 7
```

#### 실행결과 1

```py
210
```

<br>

### ⌨️ 문제 풀이

1.  경쟁사의 가성비는 `b / a` 이고 WARBOY의 가성비는 그 3배인 `(b / a) * 3` 이다.

2.  여기에 WARBOY의 가격 `c` 를 곱하면 WARBOY의 성능이 되므로 `int(b / a * 3 * c)` 를 출력한다.

    ```py
    a, b, c = map(int, stdin.readline().split())
    print(int(b/a*3*c))
    ```

3.  `B` 가 항상 `A` 의 배수라 `b // a * 3 * c` 로 정수 연산만 써도 같은 결과가 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b, c = map(int, stdin.readline().split())
print(int(b/a*3*c))
```

<br>

### 💾 느낀점

비례식 하나를 세워 바로 계산하면 끝나는 사칙연산 문제였다.
B가 A의 배수라는 조건이 있어 나누어떨어짐을 고민할 필요가 없었다.
