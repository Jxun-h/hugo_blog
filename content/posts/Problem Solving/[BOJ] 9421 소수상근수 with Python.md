---
author: ["Jxun-h"]
title: "[BOJ] 9421 소수상근수 with Python"
date: "2026-12-15 21:05:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "소수 판정", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9421" target="_blank">BOJ 9421 소수상근수</a>

<br>

### 💡 조건

1.  각 자리 숫자의 제곱의 합을 반복해서 구했을 때 **1이 되면 상근수**다.

2.  n 이하의 **소수이면서 상근수**인 수를 모두 출력한다.

3.  **수학, 소수 판정 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
20
```

#### 실행결과 1

```py
7
13
19
```

<br>

### ⌨️ 문제 풀이

1.  먼저 **에라토스테네스의 체**로 n 이하의 소수를 모두 구한다.

2.  각 소수에 대해 **자릿수 제곱의 합**을 반복해서 계산한다.

    ```py
    temp = sum(map(lambda x: int(x) ** 2, nums))
    ```

3.  1이 되면 상근수다.
    1이 되지 않으면 **같은 값이 다시 나타나 순환**하므로, 그때 멈춘다.

    ```py
    if check_dict.get(index):
        break
    ```

4.  나왔던 값을 딕셔너리에 기록해 두고 다시 나오는지 확인하는 방식이다.
    이 처리가 없으면 반복이 끝나지 않는다.

5.  두 조건(소수·상근수) 중 **소수를 먼저** 걸러 확인할 수를 크게 줄였다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
answer = []


def get_prime():
    p = []
    visited = [1 for _ in range(n + 1)]
    visited[0], visited[1] = 0, 0

    for i in range(2, n + 1):
        if visited[i] == 1:
            p.append(i)
            for j in range(2 * i, n + 1, i):
                visited[j] = 0

    return p


prime = get_prime()

for i in prime:
    check_dict = {}

    nums = str(i)

    while 1:
        temp = sum(map(lambda x: int(x) ** 2, nums))
        index = int(temp)
        if temp == 1:
            answer.append(i)
            break

        if check_dict.get(index):
            break

        else:
            check_dict[index] = 1

        nums = str(temp)


answer.sort()
for i in answer:
    print(i)
```

<br>

### 💾 느낀점

반복이 끝나지 않을 수 있는 문제라, 순환을 감지하는 처리가 반드시 필요했다.
"같은 값이 다시 나오면 영원히 돈다"는 점을 이용해 멈추는 방식은 다른 문제에서도 그대로 쓰인다.
