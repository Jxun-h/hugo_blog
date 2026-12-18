---
author: ["Jxun-h"]
title: "[Programmers] 콜라츠 추측 with Python"
date: "2026-12-18 15:11:55+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "수학", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12943" target="_blank">Programmers 12943 콜라츠 추측</a>

<br>

### 💡 조건

1.  주어진 정수 `num`이 1이 될 때까지 짝수면 2로 나누고, 홀수면 3을 곱하고 1을 더하는 작업을 반복할 때 필요한 **작업 횟수**를 반환하는 문제다.

2.  `num`은 1 이상 8,000,000 미만인 정수이며, 처음부터 1인 경우에는 `0`을 반환한다.

3.  작업을 **500번 반복**할 때까지 1이 되지 않으면 `-1`을 반환한다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| n | result |
| --- | --- |
| 6 | 8 |
| 16 | 4 |
| 626331 | -1 |

<br>

### ⌨️ 문제 풀이

1.  작업 횟수 `cnt = 0`을 초기화하고 `for x in range(0, 500)` 반복문을 돌린다.

2.  매 반복 시작 시 `num == 1`이면 현재 `cnt`를 즉시 반환하므로, 처음 입력이 1인 경우 `0`이 반환된다.

    ```py
    if num % 2 == 0:
        num /= 2
        cnt += 1
    else:
        num = num * 3 + 1
        cnt += 1
    ```

3.  짝수이면 `num /= 2`, 홀수이면 `num = num * 3 + 1`을 수행하고 `cnt`를 1 늘리며, 반복문이 끝날 때까지 1이 되지 않으면 `-1`을 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(num):
    cnt = 0
    for x in range(0,500):
        if num == 1:
            return cnt

        if num % 2 == 0:
            num /= 2
            cnt += 1
        else:
            num = num * 3 + 1
            cnt += 1

    return -1
```

<br>

### 💾 느낀점

반복 상한을 500으로 두고 시뮬레이션하는 구조는 단순했다. 다만 반복문 안에서 연산 전에만 `num == 1`을 검사해서 딱 500번째 연산에 1이 되는 경계 케이스를 놓칠 수 있고, `num /= 2` 대신 정수 나눗셈 `num //= 2`를 쓰는 편이 부동소수점 오차 없이 더 정확할 것 같다.
