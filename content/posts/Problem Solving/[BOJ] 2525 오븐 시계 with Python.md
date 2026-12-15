---
author: ["Jxun-h"]
title: "[BOJ] 2525 오븐 시계 with Python"
date: "2026-12-15 20:21:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2525" target="_blank">BOJ 2525 오븐 시계</a>

<br>

### 💡 조건

1.  현재 시각(시, 분)과 **요리에 걸리는 시간(분)** 이 주어진다.

2.  요리가 끝나는 시각을 **시와 분**으로 출력한다.

3.  시간은 24시간제이고, **자정을 넘어가면 다시 0시**부터 센다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
14 30
20
```

#### 실행결과 1

```py
14 50
```

#### 예제 2

```py
17 40
80
```

#### 실행결과 2

```py
19 0
```

#### 예제 3

```py
23 48
25
```

#### 실행결과 3

```py
0 13
```

<br>

### ⌨️ 문제 풀이

1.  분을 더한 뒤 **60으로 올림 처리**하고, 시가 24를 넘으면 24로 나눈 나머지를 쓰면 된다.

2.  제출한 코드는 그 처리를 `datetime` 에 맡겼다.
    시각을 만들고 `timedelta` 로 분을 더하면 날짜가 넘어가는 것까지 알아서 된다.

    ```py
    time = datetime.datetime.strptime(h_m, '%H %M') + datetime.timedelta(minutes=min)
    print(time.hour, time.minute)
    ```

3.  날짜가 바뀌어도 `hour` 와 `minute` 만 꺼내므로 **자정을 넘는 경우가 자연히 처리**된다.

4.  직접 계산한다면 `전체 분 = A*60 + B + C` 를 구해
    `(전체 분 // 60) % 24` 와 `전체 분 % 60` 을 출력하면 된다.

5.  요리 시간이 0일 수도 있는데, 그때는 시작 시각이 그대로 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import datetime

h_m = stdin.readline().rstrip()
min = int(stdin.readline().rstrip())

time = datetime.datetime.strptime(h_m, '%H %M') + datetime.timedelta(minutes=min)

print(time.hour, time.minute)
```

<br>

### 💾 느낀점

시와 분을 각각 올림 처리하는 대신 전부 분으로 바꾸면 나머지 연산 두 번으로 끝나는 문제다.
모듈에 맡기면 코드가 짧아지지만, 자정을 넘기는 처리를 직접 적어 보는 연습도 해 볼 만했다.
