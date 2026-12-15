---
author: ["Jxun-h"]
title: "[BOJ] 5238 Stacked Floating Mountains with Python"
date: "2026-12-15 18:28:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5238" target="_blank">BOJ 5238 Stacked Floating Mountains</a>

<br>

### 💡 조건

1.  수열이 주어졌을 때 **일반화된 피보나치 수열**인지 판별한다.

2.  i > 2인 모든 항에서 **x(i) = x(i-1) + x(i-2)** 를 만족하면 된다.

3.  맞으면 `YES`, 아니면 `NO` 를 출력한다.

4.  각 줄은 항의 개수 k와 k개의 수로 이루어진다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
6 1 1 2 3 5 8
7 1 2 2 4 6 10 16
4 2 10 12 22
```

#### 실행결과 1

```py
YES
NO
YES
```

<br>

### ⌨️ 문제 풀이

1.  정의를 그대로 확인하면 된다. **세 항씩 묶어** 앞의 두 수의 합이 세 번째와 같은지 본다.

    ```py
    if fibo[i - 1] + fibo[i] != fibo[i + 1]:
        return False
    ```

2.  하나라도 어긋나면 바로 `False` 를 돌려주고, 끝까지 통과하면 `True` 다.

3.  한 줄에 개수와 수들이 같이 들어오므로, 첫 값을 개수로 쓰고 나머지를 수열로 넘겼다.

    ```py
    print('YES' if fibo_tf(l[0], l[1:]) else 'NO')
    ```

4.  항이 두 개 이하면 확인할 쌍이 없어 반복이 돌지 않고 `YES` 가 된다.
    조건이 "i > 2인 모든 항"이므로 이 처리가 맞다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

def fibo_tf(length, fibo):
    for i in range(1, l[0] - 1):
        if fibo[i - 1] + fibo[i] != fibo[i + 1]:
            return False
    return True

for _ in range(int(stdin.readline())):
    l = list(map(int, stdin.readline().split()))
    print('YES' if fibo_tf(l[0], l[1:]) else 'NO')
```

<br>

### 💾 느낀점

정의를 조건문 하나로 옮기면 끝나는 문제라, 오히려 항이 적을 때를 어떻게 볼지가 생각할 거리였다.
"모든 항에 대해"라는 문장은 확인할 대상이 없으면 참이라는 점을 기억해 두면 이런 자리에서 헤매지 않는다.
