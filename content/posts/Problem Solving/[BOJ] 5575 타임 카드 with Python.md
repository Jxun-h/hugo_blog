---
author: ["Jxun-h"]
title: "[BOJ] 5575 타임 카드 with Python"
date: "2026-12-15 18:33:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5575" target="_blank">BOJ 5575 타임 카드</a>

<br>

### 💡 조건

1.  세 직원의 **출근 시간과 퇴근 시간**이 각각 시·분·초로 주어진다.

2.  각 직원의 **근무 시간**을 시·분·초로 한 줄씩 출력한다.

3.  출근은 7시 이후, 퇴근은 23시 이전이고 퇴근이 출근보다 항상 늦다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9 0 0 18 0 0
9 0 1 18 0 0
12 14 52 12 15 30
```

#### 실행결과 1

```py
9 0 0
8 59 59
0 0 38
```

<br>

### ⌨️ 문제 풀이

1.  시·분·초를 빼면 되는데, **초에서 빌림이 생기는 경우**를 직접 처리하면 조건이 늘어난다.

2.  그래서 `datetime` 모듈에 맡겼다. 퇴근 시각을 시각으로 만들고,
    출근 시각을 **기간(`timedelta`)으로 빼면** 근무 시간이 나온다.

    ```py
    a_t = datetime.datetime.strptime(' '.join(...), '%H %M %S')
    a_result = a_t - datetime.timedelta(hours=a[0], minutes=a[1], seconds=a[2])
    ```

3.  결과에서 `hour`·`minute`·`second` 를 꺼내 출력했다.

4.  퇴근이 항상 출근보다 늦고 둘 다 같은 날이라 **날짜를 넘어가는 경우**를 신경 쓰지 않아도 된다.

5.  전부 초로 바꿔 빼고 다시 시·분·초로 되돌리는 방법이 더 짧다.
    `datetime` 을 쓴 것은 빌림 처리를 직접 적고 싶지 않아서였다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import datetime

a = list(map(int, stdin.readline().rstrip().split()))
b = list(map(int, stdin.readline().rstrip().split()))
c = list(map(int, stdin.readline().rstrip().split()))

a_t = datetime.datetime.strptime(' '.join(list(map(str, a[3:]))), '%H %M %S')
b_t = datetime.datetime.strptime(' '.join(list(map(str, b[3:]))), '%H %M %S')
c_t = datetime.datetime.strptime(' '.join(list(map(str, c[3:]))), '%H %M %S')

a_result = a_t - datetime.timedelta(hours=a[0], minutes=a[1], seconds=a[2])
b_result = b_t - datetime.timedelta(hours=b[0], minutes=b[1], seconds=b[2])
c_result = c_t - datetime.timedelta(hours=c[0], minutes=c[1], seconds=c[2])

print(a_result.hour, a_result.minute, a_result.second)
print(b_result.hour, b_result.minute, b_result.second)
print(c_result.hour, c_result.minute, c_result.second)
```

<br>

### 💾 느낀점

시간 계산은 초로 환산해 버리면 단순해지는데, 그때는 모듈을 쓰는 쪽이 편해 보였다.
모듈에 맡기면 코드는 길어지지만 자리올림과 빌림을 직접 적지 않아도 되는 장점이 있었다.
