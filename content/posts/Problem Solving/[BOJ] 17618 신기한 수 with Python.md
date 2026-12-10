---
author: ["Jxun-h"]
title: "[BOJ] 17618 신기한 수 with Python"
date: "2026-12-10 10:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17618" target="_blank">BOJ 17618 신기한 수</a>

<br>

### 💡 조건

1.  어떤 수의 **모든 자릿수의 합으로 그 수가 나누어떨어지면** 신기한 수라고 한다. (예: 18은 1+8=9로 나누어진다)

2.  N이 주어질 때 **N 이하의 신기한 수의 개수**를 출력한다. (1 ≤ N ≤ 10,000,000)

3.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9
```

#### 실행결과 1

```py
9
```

#### 예제 2

```py
21
```

#### 실행결과 2

```py
14
```

<br>

### ⌨️ 문제 풀이

1.  1부터 N까지 모두 확인하는 방식으로 풀었다.

2.  한 자리 수는 자기 자신으로 나누어떨어지므로 **10 미만은 모두 신기한 수**다.
    10도 1+0=1로 나누어지므로 11 미만을 묶어 그냥 셌다.

    ```py
    if step < 11:
        result += 1
    ```

3.  그 위로는 수를 문자열로 바꿔 자릿수를 더한 뒤 나누어떨어지는지 본다.

    ```py
    if step % sum(list(map(int, list(str(step))))) == 0:
        result += 1
    ```

4.  자릿수 합은 최대 8자리라 더하는 비용이 작고, N이 1천만이라 전체를 도는 것이 가능하다.

5.  나눗셈의 나머지가 0인지만 보면 되므로 몫은 필요 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
result = 0

for step in range(1, n + 1):
    if step < 11:
        result += 1
    else:
        if step % sum(list(map(int, list(str(step))))) == 0:
            result += 1

print(result)
```

<br>

### 💾 느낀점

범위가 1천만이라 전부 돌아도 되는지 먼저 가늠해 보고 시작한 문제였다.
자릿수 합을 구할 때 문자열로 바꿔 더하는 방식이 짧아서 그대로 썼다.
