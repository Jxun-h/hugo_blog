---
author: ["Jxun-h"]
title: "[BOJ] 2312 수 복원하기 with Python"
date: "2026-12-15 20:15:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "소수 판정", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2312" target="_blank">BOJ 2312 수 복원하기</a>

<br>

### 💡 조건

1.  양의 정수 N을 **소인수분해**한다.

2.  각 인수와 **곱해진 횟수**를 한 줄에 하나씩, 인수가 증가하는 순으로 출력한다.

3.  N은 100,000 이하이고 테스트 케이스가 여러 개다.

4.  **수학, 소수 판정 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
6
24
```

#### 실행결과 1

```py
2 1
3 1
2 3
3 1
```

<br>

### ⌨️ 문제 풀이

1.  2부터 차례로 나누며 **나누어떨어지는 동안 계속 나눈다.**
    작은 수부터 보기 때문에 걸리는 수는 항상 소수다.

    ```py
    while arr[i] and n % i == 0:
        res[i] = res.get(i, 0) + 1
        n //= i
    ```

2.  **제곱근을 넘어서면 멈춘다.** 남은 값이 1이 아니면 그 자체가 소인수다.

    ```py
    if i * i > n:
        break
    ...
    if n != 1:
        res[n] = res.get(n, 0) + 1
    ```

3.  횟수는 딕셔너리에 모았다. 작은 인수부터 넣으므로 출력 순서가 그대로 맞는다.

4.  제출한 코드에는 체를 만들려는 함수가 있지만,
    `if i is True` 가 정수에 대해 **항상 거짓**이라 실제로는 아무것도 걸러 내지 않는다.
    작은 수부터 나누는 방식 덕분에 결과는 맞는다.

5.  체를 제대로 만들면 나눠 볼 후보를 소수로 줄일 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def is_prime():
    arr[0] = arr[1] = False

    for i in range(int(1e5 + 1) // 2 - 1):
        if i is True:
            temp = i
            while temp < (int(1e5 + 1) // 2):
                temp += temp
                arr[temp] = False


arr = [True for _ in range(int(1e5 + 1) // 2 - 1)]
is_prime()

for _ in range(int(stdin.readline())):
    res = {}
    n = int(stdin.readline())

    for i in range(2, int(1e5) // 2 - 1):
        if i * i > n:
            break
            
        while arr[i] and n % i == 0:
            if i not in res:
                res[i] = 1
            else:
                res[i] += 1

            n //= i

    if n != 1:
        if n not in res:
            res[n] = 1
        else:
            res[n] += 1

    for key, val in res.items():
        print(key, val)
```

<br>

### 💾 느낀점

소인수분해의 기본 틀을 쓰면서 제곱근까지만 보는 최적화를 함께 적용한 문제였다.
체를 만들려던 부분이 실제로는 동작하지 않는데도 답이 맞았다는 점은, 코드가 통과했다고 의도대로 도는 건 아니라는 걸 보여 준다.
