---
author: ["Jxun-h"]
title: "[BOJ] 25238 가희와 방어율 무시 with Python"
date: "2026-12-18 10:57:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25238" target="_blank">BOJ 25238 가희와 방어율 무시</a>

<br>

### 💡 조건

1.  몬스터의 방어율 **a** (0 ≤ a ≤ 500)와 유저의 방어율 무시(방무) **b** (0 ≤ b ≤ 100)가 주어진다.

2.  유저가 체감하는 방어율은 **a에서 a의 b%를 뺀 값**이다.

3.  체감 방어율이 **100 미만**이면 대미지를 줄 수 있으므로 `1`, 100 이상이면 `0` 을 출력한다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
200 20
```

#### 실행결과 1

```py
0
```

#### 예제 2

```py
90 0
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
336 71
```

#### 실행결과 3

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  방어율 `a` 와 방무 `b` 를 입력받는다.

2.  `b != 0` 이면 무시되는 수치 `temp = a * (b / 100)` 를 구해 `res = a - temp` 로 체감 방어율을 계산하고, `b == 0` 이면 `res = a` 로 둔다.

    ```py
    if b != 0:
        temp = a * (b / 100)
        res = a - temp
    else:
        res = a
    ```

3.  `res < 100` 이면 `1`, 그렇지 않으면 `0` 을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b = map(int, stdin.readline().split())
if b != 0:
    temp = a * (b / 100)
    res = a - temp
else:
    res = a
    
if res < 100:
    print(1)
else:
    print(0)
```

<br>

### 💾 느낀점

백분율 감소 식 `a - a * (b / 100)` 을 그대로 옮겨 100 미만인지 판별하면 되는 문제였다.
방무가 100 미만일 때가 아니라 체감 방어율이 100 미만일 때 1을 출력한다는 기준만 정확히 확인했다.
