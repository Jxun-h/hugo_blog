---
author: ["Jxun-h"]
title: "[BOJ] 2884 알람 시계 with Python"
date: "2026-12-15 20:25:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2884" target="_blank">BOJ 2884 알람 시계</a>

<br>

### 💡 조건

1.  알람 시각이 **시와 분**으로 주어진다.

2.  **45분 앞선** 시각을 출력한다.

3.  **24시간제**이고, 0시 이전으로 가면 전날 23시대로 넘어간다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 10
```

#### 실행결과 1

```py
9 25
```

#### 예제 2

```py
0 30
```

#### 실행결과 2

```py
23 45
```

#### 예제 3

```py
23 40
```

#### 실행결과 3

```py
22 55
```

<br>

### ⌨️ 문제 풀이

1.  45분을 빼면 분이 음수가 될 수 있고, 그러면 시도 하나 줄어든다.

2.  제출한 코드는 그 처리를 `datetime` 에 맡겼다.
    시각을 만들고 `timedelta(minutes=45)` 를 빼면 된다.

    ```py
    k = datetime.datetime.strptime('{}:{}'.format(a, b), "%H:%M")
    print(*list(map(int, datetime.datetime.strftime(k - datetime.timedelta(minutes=45), "%H:%M").split(':'))))
    ```

3.  0시 이전으로 내려가면 날짜가 전날로 바뀌지만, **시와 분만 꺼내므로** 23시대가 올바로 나온다.

4.  직접 계산한다면 전체 분으로 바꿔 45를 빼고
    `(전체 분 % 1440)` 으로 하루 범위에 맞춘 뒤 시와 분으로 되돌리면 된다.

5.  `strftime` 으로 두 자리 문자열을 만든 뒤 다시 정수로 바꾼 것은, **앞의 0을 없애기 위해서**다.

<br>

### 🖥 소스 코드

```py
import datetime
from sys import stdin

a, b = stdin.readline().rstrip().split()
k = datetime.datetime.strptime('{}:{}'.format(a, b), "%H:%M")
print(*list(map(int, datetime.datetime.strftime(k - datetime.timedelta(minutes=45), "%H:%M").split(':'))))
```

<br>

### 💾 느낀점

자정을 넘어가는 뺄셈이라 직접 쓰면 조건문이 생기는데, 모듈에 맡기면 그 부분이 사라진다.
다만 출력에서 앞의 0을 없애려고 문자열과 정수를 오가는 부분은 조금 돌아간 느낌이다.
