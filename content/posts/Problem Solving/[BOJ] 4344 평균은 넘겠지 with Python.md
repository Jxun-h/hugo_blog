---
author: ["Jxun-h"]
title: "[BOJ] 4344 평균은 넘겠지 with Python"
date: "2026-12-15 20:36:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4344" target="_blank">BOJ 4344 평균은 넘겠지</a>

<br>

### 💡 조건

1.  학생 수 N과 **N명의 점수**가 주어진다.

2.  **평균을 넘는 학생의 비율**을 소수점 셋째 자리까지 출력한다.

3.  출력 뒤에 `%` 를 붙인다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
5 50 50 70 80 100
7 100 95 90 80 70 60 50
3 70 90 80
3 70 90 81
9 100 99 98 97 96 95 94 93 91
```

#### 실행결과 1

```py
40.000%
57.143%
33.333%
66.667%
55.556%
```

<br>

### ⌨️ 문제 풀이

1.  첫 수가 학생 수이고 나머지가 점수이므로, **슬라이싱으로 나눠** 평균을 구했다.

    ```py
    average = sum(arr[1:]) / arr[0]
    ```

2.  평균보다 **큰** 학생만 센다. 같은 경우는 넘지 않은 것이다.

3.  비율은 `센 수 / 전체 × 100` 이고, 소수점 셋째 자리까지 출력한다.

    ```py
    print('%.3f%%' % (cnt / len(arr[1:]) * 100))
    ```

4.  `%` 를 출력하려면 형식 문자열에서 `%%` 로 써야 한다.

5.  평균을 정수 나눗셈으로 구하면 값이 깎여 틀린다. 실수 나눗셈을 써야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ipt = stdin.readline

num = int(ipt().rstrip())

for step in range(num):
    cnt = 0

    arr = list(map(int, ipt().rstrip().split()))

    average = sum(arr[1:]) / arr[0]

    for x in range(1, len(arr)):
        if arr[x] > average:
            cnt += 1

    print('%.3f%%' % (cnt / len(arr[1:]) * 100))
```

<br>

### 💾 느낀점

평균을 실수로 구하는 것과 `%` 기호를 출력하는 두 가지가 이 문제의 전부였다.
"평균을 넘는다"가 초과인지 이상인지도 한 번 확인하고 넘어가야 하는 지점이었다.
