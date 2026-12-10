---
author: ["Jxun-h"]
title: "[BOJ] 17869 Simple Collatz Sequence with Python"
date: "2026-12-10 10:00:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17869" target="_blank">BOJ 17869 Simple Collatz Sequence</a>

<br>

### 💡 조건

1.  수열은 **짝수면 2로 나누고, 홀수면 1을 더하는** 규칙으로 이어진다.

2.  시작 값 n이 주어질 때, **1에 도달할 때까지 걸리는 단계 수**를 출력한다.

3.  이 수열은 항상 1에서 끝난다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
11
```

#### 실행결과 1

```py
6
```

#### 예제 2

```py
123456789
```

#### 실행결과 2

```py
39
```

<br>

### ⌨️ 문제 풀이

1.  규칙을 그대로 반복하며 횟수를 세면 된다.

2.  조건부 표현식으로 한 줄에 적었다.

    ```py
    n = n + 1 if n % 2 != 0 else n // 2
    ans += 1
    ```

3.  홀수에 1을 더하면 바로 짝수가 되므로, 홀수가 연속해서 나오는 일은 없다.
    그래서 값이 빠르게 줄어든다.

4.  나눗셈은 `//` 로 해야 정수가 유지된다.

5.  1이 되는 순간 반복이 끝나므로 마지막 단계도 빠짐없이 세어진다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
ans = 0
while n!=1:
    n = n + 1 if n % 2 != 0 else n // 2
    ans += 1
print(ans)
```

<br>

### 💾 느낀점

콜라츠 수열의 쉬운 판인데, 홀수에 1을 더하는 규칙이라 항상 끝난다는 점이 보장돼 있었다.
짝수로 바로 바뀐다는 성질 때문에 단계 수가 자릿수 정도에서 그친다.
