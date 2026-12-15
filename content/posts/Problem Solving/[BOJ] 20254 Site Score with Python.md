---
author: ["Jxun-h"]
title: "[BOJ] 20254 Site Score with Python"
date: "2026-12-16 08:55:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20254" target="_blank">BOJ 20254 Site Score</a>

<br>

### 💡 조건

1.  지역 대회와 예선의 **대학 수·팀 수**가 주어진다.

2.  정해진 가중치로 **사이트 점수**를 계산해 출력한다.

3.  **사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1 1 1
```

#### 실행결과 1

```py
100
```

#### 예제 2

```py
1 10 100 1000
```

#### 실행결과 2

```py
7696
```

<br>

### ⌨️ 문제 풀이

1.  문제에 가중치가 적혀 있으므로 그대로 곱해 더한다.

    ```py
    print(56*ur + 24*tr + 14*uo + 6*to)
    ```

2.  네 값에 각각 56, 24, 14, 6을 곱한다.

3.  입력 순서와 가중치의 짝을 헷갈리지 않는 것이 전부다.

4.  곱셈 네 번과 덧셈이라 범위 걱정도 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ur, tr, uo, to = map(int, stdin.readline().split())
print(56*ur + 24*tr + 14*uo + 6*to)
```

<br>

### 💾 느낀점

공식이 지문에 그대로 있어 옮겨 적는 문제였다.
가중치가 네 개라 입력 순서와 짝지어 두는 것만 확인하면 끝났다.
