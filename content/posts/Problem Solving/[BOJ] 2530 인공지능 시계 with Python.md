---
author: ["Jxun-h"]
title: "[BOJ] 2530 인공지능 시계 with Python"
date: "2026-12-15 20:21:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2530" target="_blank">BOJ 2530 인공지능 시계</a>

<br>

### 💡 조건

1.  현재 시각(시, 분, 초)과 **요리에 걸리는 시간(초)** 이 주어진다.

2.  요리가 끝나는 시각을 **시, 분, 초**로 출력한다.

3.  걸리는 시간은 500,000초까지 가능하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
14 30 0
200
```

#### 실행결과 1

```py
14 33 20
```

#### 예제 2

```py
17 40 45
6015
```

#### 실행결과 2

```py
19 21 0
```

#### 예제 3

```py
23 48 59
2515
```

#### 실행결과 3

```py
0 30 54
```

<br>

### ⌨️ 문제 풀이

1.  2525의 초 단위 버전이다. 같은 방식으로 `datetime` 에 맡겼다.

    ```py
    time = datetime.datetime.strptime(h_m, '%H %M %S') + datetime.timedelta(seconds=second)
    print(time.hour, time.minute, time.second)
    ```

2.  걸리는 시간이 50만 초라 **며칠이 넘어갈 수도** 있는데,
    시·분·초만 꺼내므로 날짜는 신경 쓰지 않아도 된다.

3.  직접 계산한다면 전부 초로 바꿔 더한 뒤
    `(전체 // 3600) % 24`, `(전체 // 60) % 60`, `전체 % 60` 을 출력하면 된다.

4.  분과 초 모두 60으로 끊어야 해서, 직접 쓸 때는 나머지 연산이 하나 더 들어간다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import datetime

h_m = stdin.readline().rstrip()
second = int(stdin.readline().rstrip())

time = datetime.datetime.strptime(h_m, '%H %M %S') + datetime.timedelta(seconds=second)

print(time.hour, time.minute, time.second)
```

<br>

### 💾 느낀점

2525를 풀고 바로 이어서 푸니 같은 틀에 단위만 하나 더해진 문제였다.
며칠이 넘어가도 괜찮다는 것을 확인하고 나면 모듈을 쓰는 쪽이 마음이 편했다.
