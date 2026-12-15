---
author: ["Jxun-h"]
title: "[BOJ] 13908 비밀번호 with Python"
date: "2026-12-15 22:22:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13908" target="_blank">BOJ 13908 비밀번호</a>

<br>

### 💡 조건

1.  비밀번호는 **n자리**이고, **반드시 들어가는 숫자 m개**를 알고 있다.

2.  가능한 비밀번호의 개수를 출력한다.

3.  n은 7 이하다.

4.  **브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 1
7
```

#### 실행결과 1

```py
19
```

#### 예제 2

```py
2 2
3 4
```

#### 실행결과 2

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  n이 7 이하라 모든 비밀번호가 **최대 1,000만 개**다. 전부 확인해도 된다.

2.  각 수를 **n자리 문자열로 만들고**(앞을 0으로 채움), 알고 있는 숫자가 모두 들어 있는지 본다.

    ```py
    if check('0' * (n - len(str(i))) + str(i)):
        ans += 1
    ```

3.  앞의 0을 채우지 않으면 `007` 같은 비밀번호를 놓친다.

4.  m이 0이면 조건이 없으므로 모든 수가 답이 된다.

5.  포함·배제 원리로 세면 반복 없이 구할 수 있지만, 범위가 작아 전부 확인하는 쪽이 간단하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
needs = list(map(int, stdin.readline().split()))
ans = 0


def check(num):
    for v in needs:
        if str(v) not in num:
            return False
    return True


for i in range(10 ** n):
    if check('0' * (n - len(str(i))) + str(i)):
        ans += 1

print(ans)
```

<br>

### 💾 느낀점

범위를 먼저 가늠해 보면 1,000만이라 완전 탐색으로 충분하다는 판단이 선다.
앞을 0으로 채우는 처리를 빠뜨리면 자릿수가 짧은 비밀번호를 통째로 놓치게 된다.
