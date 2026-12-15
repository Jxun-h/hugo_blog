---
author: ["Jxun-h"]
title: "[BOJ] 6763 Speed fines are not fine! with Python"
date: "2026-12-15 18:40:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6763" target="_blank">BOJ 6763 Speed fines are not fine!</a>

<br>

### 💡 조건

1.  제한 속도와 실제 속도가 각각 한 줄씩 주어진다.

2.  초과한 속도에 따라 벌금 안내 문구를 출력한다.
    **1~20은 $100, 21~30은 $270, 31 이상은 $500** 이다.

3.  초과하지 않았으면 제한 속도 이내라는 문구를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
100
131
```

#### 실행결과 1

```py
You are speeding and your fine is $500.
```

#### 예제 2

```py
40
39
```

#### 실행결과 2

```py
Congratulations, you are within the speed limit!
```

#### 예제 3

```py
100
120
```

#### 실행결과 3

```py
You are speeding and your fine is $100.
```

<br>

### ⌨️ 문제 풀이

1.  **초과한 양**을 먼저 구해 두면 분기가 그 값 하나로 정리된다.

    ```py
    check = speed - max_s
    ```

2.  0 이하면 제한 속도 이내다. 제한 속도와 같은 경우도 여기에 들어간다.

3.  나머지는 표의 구간을 그대로 조건문으로 옮겼다.

    ```py
    elif 1 <= check <= 20:
    elif 21 <= check <= 30:
    elif 31 <= check:
    ```

4.  파이썬은 `1 <= check <= 20` 처럼 **범위를 이어서** 쓸 수 있어 표와 모양이 비슷해진다.

5.  출력 문구는 대소문자와 문장부호까지 그대로 맞춰야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

max_s = int(stdin.readline().rstrip())
speed = int(stdin.readline().rstrip())
check = speed - max_s

if check <= 0:
    print('Congratulations, you are within the speed limit!')
elif 1 <= check <= 20:
    print('You are speeding and your fine is $100.')
elif 21 <= check <= 30:
    print('You are speeding and your fine is $270.')
elif 31 <= check:
    print('You are speeding and your fine is $500.')
```

<br>

### 💾 느낀점

표로 주어진 조건을 그대로 옮기는 문제라, 구간을 이어 쓰는 문법이 읽기에 도움이 됐다.
계산보다 문구를 정확히 옮기는 데 더 신경을 썼다.
