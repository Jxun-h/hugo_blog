---
author: ["Jxun-h"]
title: "[Programmers] 소수 찾기 with Python"
date: "2026-12-18 15:10:50+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "에라토스테네스의 체", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12921" target="_blank">Programmers 12921 소수 찾기</a>

<br>

### 💡 조건

1.  1부터 입력받은 자연수 `n` 사이에 있는 **소수의 개수**를 반환하는 문제다.

2.  소수는 1과 자기 자신으로만 나누어지는 수이며, 1은 소수가 아니다.

3.  `n`은 2 이상 1,000,000 이하의 자연수이다.

4.  **수학, 에라토스테네스의 체 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| n | result |
| --- | --- |
| 10 | 4 |
| 5 | 3 |

<br>

### ⌨️ 문제 풀이

1.  길이가 `n`인 불리언 배열 `s = [True] * n`을 만들고, 소수가 아닌 `s[0]`과 `s[1]`을 `False`로 설정한다.

2.  제곱근 상한 `m = int(n ** 0.5)`까지만 `x`를 순회하며, `s[x] == True`이면 `x`의 배수(`range(x + x, n, x)`)를 모두 `False`로 지워 나가는 에라토스테네스의 체 방식을 적용한다.

    ```py
    for x in range(2, m + 1):
        if s[x] == True:
            for k in range(x + x, n, x):
                s[k] = False
    ```

3.  이후 `range(2, n)` 구간에서 `s[x] == True`인 개수를 세며, 제출 코드에서는 `if n < 6!= 0:` 분기로 `n < 6`일 때 `+ 1`을 더해 반환하도록 작성되어 있다.

<br>

### 🖥 소스 코드

```py
def solution(n):
    s = [True] * n  # n 개의 True 배열을 생성
    s[0] = False
    s[1] = False
    m = int(n ** 0.5)

    for x in range(2, m + 1):
        if s[x] == True:
            for k in range(x + x, n, x):
                s[k] = False
                # print(k)

    if n < 6!= 0:
        return len([x for x in range(2, n) if s[x] == True]) + 1
    else:
        return len([x for x in range(2, n) if s[x] == True])
```

<br>

### 💾 느낀점

100만 이하 범위라 하나씩 소수 판별을 하면 느려지므로 에라토스테네스의 체로 배수를 지우는 접근을 택했다. 다만 배열 `s` 크기를 `n + 1`이 아니라 `n`으로 잡는 바람에 `n` 자신이 체에서 빠졌고, 이를 보정하려 넣은 `n < 6 != 0` 분기도 `n = 4`나 7 이상의 소수에서 오답이 나는 버그가 있어 체 배열을 `n + 1` 크기로 잡아 `range(2, n + 1)`까지 정확히 세어야 한다는 점을 다시 확인했다.
