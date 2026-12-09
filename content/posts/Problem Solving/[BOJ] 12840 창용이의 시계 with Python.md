---
author: ["Jxun-h"]
title: "[BOJ] 12840 창용이의 시계 with Python"
date: "2026-12-09 17:17:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12840" target="_blank">BOJ 12840 창용이의 시계</a>

<br>

### 💡 조건

1.  현재 시각이 `h m s` 로 주어진다. (0 ≤ h ≤ 23, 0 ≤ m ≤ 59, 0 ≤ s ≤ 59)

2.  쿼리의 개수 q가 주어지고, 각 쿼리는 T로 시작한다. (1 ≤ q ≤ 100,000, 0 ≤ c ≤ 10,000,000)

3.  **T가 1** 이면 시계를 앞으로 c초, **T가 2** 면 뒤로 c초 돌린다.

4.  **T가 3** 이면 현재 시계의 시각을 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
0 1 0
4
1 4263
3
2 1175
3
```

#### 실행결과 1

```py
1 12 3
0 52 28
```

<br>

### ⌨️ 문제 풀이

1.  초 단위로 직접 계산해도 되지만, **`datetime` 모듈에 맡기면** 자정을 넘나드는 처리를 신경 쓰지 않아도 된다.

2.  매 쿼리마다 현재 시각을 `HH:MM:SS` 문자열로 만든 뒤 `strptime` 으로 시각 객체로 바꾼다.

    ```py
    hms = '%02d:%02d:%02d' % (h, m, s)
    hms_ = dt.datetime.strptime(hms, '%H:%M:%S')
    ```

3.  앞으로 돌릴 때는 `timedelta` 를 더하고, 뒤로 돌릴 때는 뺀다.
    더하거나 빼고 나면 시·분·초를 다시 꺼내 보관한다.

4.  **T가 3인 쿼리는 값이 하나뿐**이라, 두 값으로 나눠 담는 자리에서 예외가 난다.
    그 예외를 출력 신호로 삼았다.

    ```py
    except:
        print(h, m, s)
    ```

5.  입력을 읽는 줄까지 `try` 안에 넣어야 이 방식이 성립한다.

6.  c가 1,000만까지라 하루를 여러 번 넘길 수 있는데, `timedelta` 가 날짜까지 함께 넘겨 주므로 시각만 꺼내 쓰면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import datetime as dt

h, m, s = map(int, stdin.readline().rstrip().split())

for step in range(int(stdin.readline().rstrip())):
    hms = '%02d:%02d:%02d' % (h, m, s)

    try:
        chk, c = map(int, stdin.readline().rstrip().split())
        hms_ = dt.datetime.strptime(hms, '%H:%M:%S')
        if chk == 1:
            hms_ += dt.timedelta(seconds=c)
        else:
            hms_ -= dt.timedelta(seconds=c)

        h, m, s = hms_.hour, hms_.minute, hms_.second

    except:
        print(h, m, s)
```

<br>

### 💾 느낀점

시각 계산을 직접 하면 음수 처리와 자정 넘김에서 실수하기 쉬운데, 표준 모듈에 맡기니 그 부분이 통째로 사라졌다.
쿼리 종류를 값의 개수로 구분한 부분은 예외를 흐름 제어에 쓴 셈이라 호불호가 갈릴 것 같다.
