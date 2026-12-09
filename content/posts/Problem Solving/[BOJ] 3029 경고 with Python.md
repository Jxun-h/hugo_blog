---
author: ["Jxun-h"]
title: "[BOJ] 3029 경고 with Python"
date: "2026-12-09 10:12:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3029" target="_blank">BOJ 3029 경고</a>

<br>

### 💡 조건

1.  현재 시간과 나트륨을 던질 시간이 `hh:mm:ss` 형식으로 주어진다.

2.  **얼마나 기다려야 하는지**를 같은 형식으로 출력한다.

3.  기다리는 시간은 **적어도 1초, 많아야 24시간**이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
20:00:00
04:00:00
```

#### 실행결과 1

```py
08:00:00
```

#### 예제 2

```py
12:34:56
14:36:22
```

#### 실행결과 2

```py
02:01:26
```

<br>

### ⌨️ 문제 풀이

1.  시각 뺄셈이므로 `datetime` 에 맡긴다.
    두 시각을 `strptime` 으로 읽으면 뺄셈이 바로 된다.

2.  문제는 던질 시간이 **다음 날로 넘어가는 경우**다.
    그런데 `a - b` 의 결과를 자정에서 다시 빼면 그 처리가 저절로 된다.

    ```py
    utc = dt.strptime('00:00:00', '%H:%M:%S')
    result = dt.strftime(utc - (a - b), '%H:%M:%S')
    ```

3.  `a` 가 현재 시간, `b` 가 던질 시간이다.
    `a - b` 는 "이미 지난 시간"이고, 자정에서 그만큼 빼면 "남은 시간"이 된다.
    던질 시간이 더 늦으면 `a - b` 가 음수라 결과가 앞으로 가므로 역시 맞는다.

4.  출력은 다시 `strftime` 으로 `hh:mm:ss` 형식으로 뽑는다.

5.  마지막으로 **두 시각이 같은 경우**만 따로 본다.
    계산 결과는 `00:00:00` 이지만 적어도 1초는 기다린다고 했으므로 하루를 꼬박 기다리는 것이고, `24:00:00` 을 출력해야 한다.

    ```py
    if result == '00:00:00':
        print('24:00:00')
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin
from datetime import datetime as dt

a = dt.strptime(stdin.readline().rstrip(), '%H:%M:%S')
b = dt.strptime(stdin.readline().rstrip(), '%H:%M:%S')
utc = dt.strptime('00:00:00', '%H:%M:%S')


result = dt.strftime(utc - (a - b), '%H:%M:%S')

if result == '00:00:00':
    print('24:00:00')
else:
    print(result)
```

<br>

### 💾 느낀점

자정에서 빼는 한 줄로 날짜를 넘는 경우까지 한꺼번에 처리된 게 재미있었다.
대신 경계인 `00:00:00` 이 "0초"가 아니라 "24시간"이라는 건 계산이 아니라 문제 조건에서 나오는 것이라, 식만 세워서는 놓치기 쉬웠다.
