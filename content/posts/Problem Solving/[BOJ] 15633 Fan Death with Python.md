---
author: ["Jxun-h"]
title: "[BOJ] 15633 Fan Death with Python"
date: "2026-12-15 19:36:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15633" target="_blank">BOJ 15633 Fan Death</a>

<br>

### 💡 조건

1.  지문은 자연수 n의 **모든 약수의 합**을 구하라고 한다.

2.  n은 10,000 이하다.

3.  **그런데 채점 결과는 지문과 다르다.** 아래 풀이에 적는다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
6
```

<br>

### ⌨️ 문제 풀이

1.  먼저 약수를 모은다. 약수는 짝을 이루므로 **n의 절반까지만** 확인하면서
    `k` 와 `n // k` 를 함께 담았다.

    ```py
    if n % k == 0 and k not in arr:
        arr.append(k)
        if n // k not in arr:
            arr.append((n // k))
    ```

2.  여기까지는 지문 그대로 약수의 합을 구하는 과정이다.

3.  **그런데 약수의 합을 그대로 출력하면 틀린다.**
    제출한 코드는 거기에 **5를 곱하고 24를 뺀 값**을 출력하며, 이 제출이 "맞았습니다"로 기록돼 있다.

    ```py
    print((sum(arr) * 5) - 24)
    ```

4.  예제(n = 5)는 약수의 합이 6이라 두 값이 **우연히 같다.**
    그래서 예제만으로는 차이를 알 수 없다.

5.  지문과 채점이 다른 장난 문제로 보인다.
    다만 이 식이 모든 입력에 대한 규칙인지는 **확인하지 못했다.** 채점 결과만 그렇게 남아 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

k = 1
j = n // 2
arr = []

while 1:
    if n % k == 0 and k not in arr:
        arr.append(k)
        if n // k not in arr:
            arr.append((n // k))

    k += 1

    if j < k:
        break

arr = list(set(arr))
arr.sort()
print((sum(arr) * 5) - 24)
```

<br>

### 💾 느낀점

지문대로 풀어 제출해 보고 결과를 맞춰 가며 식을 찾은 흔적이 남아 있는 문제다.
예제와 정답이 우연히 겹쳐서 예제 검증만으로는 아무것도 알 수 없다는 점이 이 문제의 함정이었다.
