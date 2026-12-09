---
author: ["Jxun-h"]
title: "[BOJ] 1942 디지털시계 with Python"
date: "2026-12-09 09:42:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1942" target="_blank">BOJ 1942 디지털시계</a>

<br>

### 💡 조건

1.  시각 `hh:mm:ss` 에서 콜론을 뺀 정수를 **시계 정수**라고 한다.
    17:05:13 은 170513, 00:07:37 은 737 이다.

2.  시작 시각과 끝 시각이 주어지면, 그 구간(양 끝 포함)에 들어가는 시계 정수 중 **3의 배수의 개수**를 구한다.

3.  구간은 **자정을 넘어갈 수 있다.** 다만 전체 길이는 항상 24시간보다 작다.

4.  입력은 세 줄이고 각 줄마다 답을 한 줄씩 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
00:59:58 01:01:24
22:47:03 01:03:24
00:00:09 00:03:37
```

#### 실행결과 1

```py
29
2727
70
```

<br>

### ⌨️ 문제 풀이

1.  구간의 최대 길이가 하루(86400초)라 **1초씩 전부 세어도** 충분하다.

2.  시각 계산은 직접 하지 않고 `datetime` 에 맡긴다.
    `strptime` 으로 문자열을 시각으로 바꾸고, 1초씩 더할 때는 `timedelta` 를 쓴다.

    ```py
    start_t = dt.datetime.strptime(time_arr[0], '%H:%M:%S')
    end_t = dt.datetime.strptime(time_arr[1], '%H:%M:%S')
    ```

3.  시계 정수는 다시 `strftime('%H%M%S')` 으로 뽑아 정수로 바꾼 뒤 3으로 나눠떨어지는지 본다.

    ```py
    str_num = int(start_t.strftime('%H%M%S'))
    if str_num % 3 == 0:
        cnt += 1
    ```

4.  자정을 넘는 구간도 따로 처리할 필요가 없다.
    `timedelta` 로 더하면 날짜만 넘어가고 `%H%M%S` 는 다시 000000 부터 시작하기 때문이다.

5.  끝 조건은 **시각 문자열이 끝 시각과 같아질 때**로 잡는다.
    세고 나서 비교하므로 끝 시각도 개수에 포함된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import datetime as dt

for step in range(3):
    time_arr = list(stdin.readline().split())
    start_t = dt.datetime.strptime(time_arr[0], '%H:%M:%S')
    end_t = dt.datetime.strptime(time_arr[1], '%H:%M:%S')
    cnt = 0
    while True:
        str_num = int(start_t.strftime('%H%M%S'))

        if str_num % 3 == 0:
            cnt += 1

        if start_t.strftime('%H%M%S') == end_t.strftime('%H%M%S'):
            break

        start_t += dt.timedelta(seconds=1)

    print(cnt)
```

<br>

### 💾 느낀점

자정을 넘는 경우를 조건문으로 나눠야 하나 싶었는데, 날짜까지 들고 다니는 `datetime` 을 쓰니 그 처리가 저절로 됐다.
시간 계산은 직접 만들수록 경계에서 틀리기 쉬워서 표준 모듈에 맡기는 쪽이 편한 것 같다.
