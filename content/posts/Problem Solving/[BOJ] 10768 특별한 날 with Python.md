---
author: ["Jxun-h"]
title: "[BOJ] 10768 특별한 날 with Python"
date: "2026-12-09 11:07:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10768" target="_blank">BOJ 10768 특별한 날</a>

<br>

### 💡 조건

1.  월과 일을 입력받아 **2월 18일**과 비교한다.

2.  그 전이면 `Before`, 후면 `After`, 같으면 `Special` 을 출력한다.

3.  월은 1~12, 일은 1~31 이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
7
```

#### 실행결과 1

```py
Before
```

#### 예제 2

```py
8
31
```

#### 실행결과 2

```py
After
```

#### 예제 3

```py
2
18
```

#### 실행결과 3

```py
Special
```

<br>

### ⌨️ 문제 풀이

1.  **월을 먼저 보고**, 월이 같을 때만 일을 본다.
    날짜 비교의 기본 순서다.

    ```py
    if m < 2:
        print('Before')
    elif m > 2:
        print('After')
    ```

2.  월이 2월이면 다시 일을 세 갈래로 나눈다.

    ```py
    if d > 18:
        print('After')
    elif d < 18:
        print('Before')
    else:
        print('Special')
    ```

3.  월과 일을 하나의 수로 합쳐(`m * 100 + d`) 비교하는 방법도 있지만,
    중첩 분기가 문제의 설명과 모양이 같아 읽기 쉽다.

4.  두 값이 각각 다른 줄에 오므로 입력을 두 번 읽는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

m, d = int(stdin.readline().rstrip()), int(stdin.readline().rstrip())

if m < 2:
    print('Before')
elif m > 2:
    print('After')
else:
    if d > 18:
        print('After')
    elif d < 18:
        print('Before')
    else:
        print('Special')
```

<br>

### 💾 느낀점

비교 순서만 지키면 되는 문제라, 조건문을 어떻게 겹치느냐가 전부였다.
월을 먼저 거르고 같은 달에서만 일을 보는 구조는 날짜를 다루는 어떤 문제에서도 그대로 쓸 수 있다.
