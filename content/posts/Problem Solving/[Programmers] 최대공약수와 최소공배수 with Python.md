---
author: ["Jxun-h"]
title: "[Programmers] 최대공약수와 최소공배수 with Python"
date: "2026-12-18 15:11:50+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "정수론", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12940" target="_blank">Programmers 12940 최대공약수와 최소공배수</a>

<br>

### 💡 조건

1.  1 이상 1,000,000 이하의 두 자연수 `n`, `m`의 **최대공약수**와 **최소공배수**를 구하는 문제다.

2.  반환 배열은 `[최대공약수, 최소공배수]` 순서로 구성한다.

3.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| n | m | return |
| --- | --- | --- |
| 3 | 12 | [3, 12] |
| 2 | 5 | [1, 10] |

<br>

### ⌨️ 문제 풀이

1.  최대공약수 `gy = 1`, 최소공배수 `gb = 1`로 초기화한다.

2.  첫 번째 반복문에서 `max(n, m)`부터 `1000000` 미만까지 올라가며 `n`과 `m`으로 동시에 나누어 떨어지는 첫 수 `step`을 만나면 `gb`에 저장하고 `break`한다.

    ```py
    for step in range(max(n,m), 1000000):
        if (step % n == 0) and (step % m == 0):
            gb = step
            break
    ```

3.  두 번째 반복문에서 `max(n, m)`부터 `2`까지 내려오며 두 수를 동시에 나누는 첫 수 `step`을 `gy`에 저장한 뒤 `[gy, gb]`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(n, m):
    gy = 1
    gb = 1
    for step in range(max(n,m), 1000000):
        if (step % n == 0) and (step % m == 0):
            gb = step
            break

    for step in range(max(n,m), 1, -1):
        if (n % step == 0) and (m % step == 0):
            gy = step
            break

    answer = [gy, gb]

    return answer
```

<br>

### 💾 느낀점

정의 그대로 반복 탐색해 최대공약수와 최소공배수를 구했지만, 최소공배수 상한을 `1000000`으로 잘라 둔 탓에 실제 최소공배수가 100만 이상인 입력에서는 `gb`가 `1`로 남는 결함이 있다. 유클리드 호제법으로 최대공약수를 구하고 `n * m // gy`로 최소공배수를 계산하는 정석 풀이가 정확도와 속도 모두 훨씬 낫다는 점을 느꼈다.
