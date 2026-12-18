---
author: ["Jxun-h"]
title: "[BOJ] 25591 푸앙이와 종윤이 with Python"
date: "2026-12-18 11:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25591" target="_blank">BOJ 25591 푸앙이와 종윤이</a>

<br>

### 💡 조건

1.  두 자릿수 양의 정수 두 개(10 이상 100 미만)가 주어진다.

2.  인도 베다수학 곱셈법에 따라 `a = 100 - x`, `b = 100 - y`, `c = 100 - (a + b)`, `d = a × b`, `q = d // 100`, `r = d % 100` 을 차례로 구한다.

3.  첫째 줄에 `a b c d q r`, 둘째 줄에 곱셈 결과의 앞 두 자리(`c + q`)와 뒤 두 자리(`r`)를 출력한다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
97 96
```

#### 실행결과 1

```py
3 4 93 12 0 12
93 12
```

#### 예제 2

```py
48 49
```

#### 실행결과 2

```py
52 51 -3 2652 26 52
23 52
```

#### 예제 3

```py
19 32
```

#### 실행결과 3

```py
81 68 -49 5508 55 8
6 8
```

<br>

### ⌨️ 문제 풀이

1.  두 정수를 `x, y` 로 입력받고 지문의 정의대로 `a, b`, `c, d`, `q, r` 을 순서대로 계산한다.

    ```py
    a, b = 100 - x, 100 - y
    c, d = 100 - (a + b), a * b
    q, r = d // 100, d % 100
    front, back = c + q, r
    ```

2.  `d` 가 100 미만일 때도 `q = 0`, `r = d` 가 되어 `c + q` 와 `r` 로 통일된 식을 그대로 쓸 수 있다.

3.  첫째 줄에 `a, b, c, d, q, r`, 둘째 줄에 `front, back` 을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

x, y = map(int, stdin.readline().split())
a, b = 100 - x, 100 - y
c, d = 100 - (a + b), a * b
q, r = d // 100, d % 100
front, back = c + q, r
print(a, b, c, d, q, r)
print(front, back)
```

<br>

### 💾 느낀점

지문에 수식이 단계별로 모두 주어져 있어서 변수를 그대로 옮겨 적기만 하면 되는 문제였다.
d가 두 자릿수를 넘지 않는 경우에도 `d // 100` 과 `d % 100` 으로 나뉘어 별도 분기가 필요 없었다.
