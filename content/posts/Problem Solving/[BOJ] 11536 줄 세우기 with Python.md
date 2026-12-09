---
author: ["Jxun-h"]
title: "[BOJ] 11536 줄 세우기 with Python"
date: "2026-12-09 08:58:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11536" target="_blank">BOJ 11536 줄 세우기</a>

<br>

### 💡 조건

1.  N개의 이름이 주어진다. 이름이 **증가하는 순**이면 `INCREASING`,
    **감소하는 순**이면 `DECREASING`, 둘 다 아니면 `NEITHER` 를 출력한다.

2.  N은 2 이상 20 이하이고 이름은 2~12자의 대문자이며 **중복되지 않는다.**

3.  **정렬, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
JOE
BOB
ANDY
AL
ADAM
```

#### 실행결과 1

```py
DECREASING
```

#### 예제 2

```py
11
HOPE
ALI
BECKY
JULIE
MEGHAN
LAUREN
MORGAN
CARLI
MEGAN
ALEX
TOBIN
```

#### 실행결과 2

```py
NEITHER
```

#### 예제 3

```py
4
GEORGE
JOHN
PAUL
RINGO
```

#### 실행결과 3

```py
INCREASING
```

<br>

### ⌨️ 문제 풀이

1.  직접 이웃끼리 비교해도 되지만, **정렬한 결과와 비교**하면 한 줄로 끝난다.

    ```py
    if arr == list(sorted(arr)):
        ans = 'INCREASING'

    if arr == list(sorted(arr, reverse=True)):
        ans = 'DECREASING'
    ```

2.  이름이 중복되지 않고 N이 2 이상이라 **두 조건이 동시에 참일 수 없다.**
    그래서 `if` 를 두 번 써도 안전하다.

3.  기본값을 `NEITHER` 로 두면 어느 쪽도 아닐 때 그대로 출력된다.

4.  N이 20 이하라 정렬을 두 번 해도 아무 부담이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = [stdin.readline().rstrip() for _ in range(n)]
ans = 'NEITHER'



if arr == list(sorted(arr)):
    ans = 'INCREASING'

if arr == list(sorted(arr, reverse=True)):
    ans = 'DECREASING'

print(ans)
```

<br>

### 💾 느낀점

"정렬된 상태인지"를 묻는 문제를 **정렬해서 비교**하는 것으로 푸는 게 조금 돌아가는 느낌이지만,
코드가 짧고 의도가 바로 읽혀서 좋았다.
