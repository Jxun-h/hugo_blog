---
author: ["Jxun-h"]
title: "[BOJ] 20499 Darius님 한타 안 함？ with Python"
date: "2026-12-16 09:02:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20499" target="_blank">BOJ 20499 Darius님 한타 안 함?</a>

<br>

### 💡 조건

1.  **K/D/A** 가 슬래시로 구분되어 한 줄에 주어진다.

2.  **K + A < D** 이거나 **D = 0** 이면 `hasu`, 아니면 `gosu` 를 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
0/5/3
```

#### 실행결과 1

```py
hasu
```

#### 예제 2

```py
12/4/5
```

#### 실행결과 2

```py
gosu
```

#### 예제 3

```py
0/0/1
```

#### 실행결과 3

```py
hasu
```

<br>

### ⌨️ 문제 풀이

1.  입력이 슬래시로 붙어 있으므로 `split('/')` 로 나눈다.

    ```py
    k, d, a = map(int, stdin.readline().split('/'))
    ```

2.  조건을 그대로 옮긴다.

    ```py
    if (k+a)<d or d == 0:
        print('hasu')
    ```

3.  **D = 0인 경우를 먼저** 보거나 `or` 로 묶어야 한다.
    K+A가 아무리 커도 D가 0이면 `hasu` 이기 때문이다.

4.  조건이 문장으로 주어져 있어 옮겨 적는 것이 전부다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

k, d, a = map(int, stdin.readline().split('/'))

if (k+a)<d or d == 0:
    print('hasu')
else:
    print('gosu')
```

<br>

### 💾 느낀점

구분자가 공백이 아니라 슬래시라는 점만 챙기면 조건 한 줄로 끝나는 문제였다.
D가 0인 특수 조건이 따로 있어서, 두 조건을 `or` 로 묶는 순서를 한 번 확인했다.
