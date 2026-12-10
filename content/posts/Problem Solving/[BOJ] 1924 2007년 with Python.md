---
author: ["Jxun-h"]
title: "[BOJ] 1924 2007년 with Python"
date: "2026-12-10 10:05:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1924" target="_blank">BOJ 1924 2007년</a>

<br>

### 💡 조건

1.  2007년 1월 1일은 **월요일**이다.

2.  2007년 x월 y일이 **무슨 요일인지** 출력한다. (1 ≤ x ≤ 12, 1 ≤ y ≤ 31)

3.  `SUN`, `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` 중 하나를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1
```

#### 실행결과 1

```py
MON
```

#### 예제 2

```py
3 14
```

#### 실행결과 2

```py
WED
```

#### 예제 3

```py
9 2
```

#### 실행결과 3

```py
SUN
```

#### 예제 4

```py
12 25
```

#### 실행결과 4

```py
TUE
```

<br>

### ⌨️ 문제 풀이

1.  월별 일수를 더해 날짜를 세도 되지만, **표준 모듈에 맡기면** 한 줄로 끝난다.

2.  `datetime.date(2007, m, d).weekday()` 는 월요일이 0인 번호를 돌려준다.

    ```py
    q = {0: 'MON', 1: 'TUE', 2: 'WED', 3: 'THU', 4: 'FRI', 5: 'SAT', 6: 'SUN'}
    print(q[datetime.date(2007, m, d).weekday()])
    ```

3.  번호와 요일 이름의 대응을 딕셔너리로 두면 조건문이 필요 없다.

4.  2007년은 윤년이 아니라 2월이 28일까지인데, 모듈이 알아서 처리해 준다.

5.  직접 풀려면 월별 일수를 배열로 두고 누적해 더한 뒤 7로 나눈 나머지를 쓰면 된다.

<br>

### 🖥 소스 코드

```py
import datetime
from sys import stdin
q = {0: 'MON', 1: 'TUE', 2: 'WED', 3: 'THU', 4: 'FRI', 5: 'SAT', 6: 'SUN'}
m, d = map(int, stdin.readline().split())
print(q[datetime.date(2007, m, d).weekday()])
```

<br>

### 💾 느낀점

날짜 계산은 직접 구현하면 월별 일수와 시작 요일을 모두 다뤄야 하는데, 모듈을 쓰면 그 부분이 통째로 사라진다.
요일 번호의 시작이 월요일이라는 점만 확인하고 표를 맞췄다.
