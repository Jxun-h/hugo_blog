---
author: ["Jxun-h"]
title: "[BOJ] 14491 9진수 with Python"
date: "2026-12-10 09:10:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14491" target="_blank">BOJ 14491 9진수</a>

<br>

### 💡 조건

1.  10진수 T가 주어진다. (1 ≤ T ≤ 10,000)

2.  T를 **9진수로 변환한 수**를 출력한다.

3.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
100
```

#### 실행결과 1

```py
121
```

<br>

### ⌨️ 문제 풀이

1.  나머지를 모아 뒤집는 대신, **큰 자리부터 몫을 떼어 내는** 방식으로 풀었다.

2.  T가 10,000 이하이므로 9<sup>4</sup> 자리까지 보면 충분하다. 그래서 지수를 4부터 0까지 내려가며 돈다.

    ```py
    for step in range(4, -1, -1):
        n = t // (9 ** step)
        result += str(n)
        t = t - (n * (9 ** step))
    ```

3.  각 자리의 값을 문자열에 이어 붙이면 **앞에서부터 순서대로** 쌓이므로 뒤집을 필요가 없다.

4.  높은 자리가 0이면 `0` 이 앞에 붙는데, 마지막에 `int` 로 바꿔 출력하면서 그 0들이 사라진다.

5.  자리 수를 미리 정해 두는 방식이라 범위가 바뀌면 지수의 시작값도 함께 바꿔야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

t = int(stdin.readline().rstrip())
result = ''

for step in range(4, -1, -1):
    n = t // (9 ** step)
    result += str(n)
    t = t - (n * (9 ** step))

print(int(result))
```

<br>

### 💾 느낀점

나머지를 모았다가 뒤집는 방법이 일반적이지만, 범위가 정해져 있으면 큰 자리부터 떼어 내는 쪽도 쓸 만했다.
앞에 붙은 0을 `int` 변환으로 떨어내는 부분이 이 코드에서 제일 간결한 대목이었다.
