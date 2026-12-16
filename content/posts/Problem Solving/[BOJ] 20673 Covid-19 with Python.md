---
author: ["Jxun-h"]
title: "[BOJ] 20673 Covid-19 with Python"
date: "2026-12-16 09:02:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20673" target="_blank">BOJ 20673 Covid-19</a>

<br>

### 💡 조건

1.  하루 평균 **신규 확진자 p**와 **신규 입원자 q**로 도시의 위험도를 분류한다.

2.  **p ≤ 50이고 q ≤ 10이면 White**, **q > 30이면 Red**, 나머지는 **Yellow** 다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
50
7
```

#### 실행결과 1

```py
White
```

#### 예제 2

```py
60
40
```

#### 실행결과 2

```py
Red
```

#### 예제 3

```py
15
12
```

#### 실행결과 3

```py
Yellow
```

<br>

### ⌨️ 문제 풀이

1.  조건을 그대로 조건문으로 옮긴다.

    ```py
    if p <= 50 and q <= 10:
        print("White")
    elif q > 30:
        print("Red")
    else:
        print("Yellow")
    ```

2.  **순서가 중요하다.** White 조건을 먼저 보지 않으면 분류가 달라진다.

3.  두 조건에 걸리지 않는 나머지가 Yellow다.

4.  조건이 세 갈래뿐이라 `elif` 로 이어 쓰면 읽기 쉽다.

<br>

### 🖥 소스 코드

```py
p = int(input())
q = int(input())
if p <= 50 and q <= 10:
    print("White")
elif q > 30:
    print("Red")
else:
    print("Yellow")
```

<br>

### 💾 느낀점

조건을 지문에서 그대로 옮기면 되는 문제지만, 확인 순서가 결과를 바꾸는 자리였다.
"나머지는 전부"라는 조건이 `else` 로 깔끔하게 떨어진다.
