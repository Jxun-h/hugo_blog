---
author: ["Jxun-h"]
title: "[BOJ] 14909 양수 개수 세기 with Python"
date: "2026-12-10 09:18:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14909" target="_blank">BOJ 14909 양수 개수 세기</a>

<br>

### 💡 조건

1.  첫째 줄에 최대 1,000,000개의 정수가 주어진다.

2.  정수의 범위는 -1,000,000 이상 1,000,000 이하다.

3.  그중 **양의 정수의 개수**를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 9 11 32 8 2 6
```

#### 실행결과 1

```py
7
```

#### 예제 2

```py
-2 0 21 3 8 17 32 -8 7 0
```

#### 실행결과 2

```py
6
```

#### 예제 3

```py
0
```

#### 실행결과 3

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  개수가 따로 주어지지 않으므로 **한 줄을 통째로 잘라** 다루면 된다.

2.  잘라낸 값들을 차례로 보며 0보다 큰 것만 센다.

    ```py
    for step in arr:
        if step > 0:
            result += 1
    ```

3.  0은 양수가 아니므로 `>` 로 비교해야 한다. `>=` 로 적으면 0까지 세어 버린다.

4.  수가 100만 개까지라 입력은 `stdin.readline` 으로 받았다.

5.  조건에 맞는 것만 세는 형태라 `sum(1 for x in arr if x > 0)` 처럼 한 줄로 줄일 수도 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = list(map(int, stdin.readline().rstrip().split()))
result = 0

for step in arr:
    if step > 0:
        result += 1

print(result)
```

<br>

### 💾 느낀점

비교 부호 하나로 답이 갈리는 문제라, 0을 어떻게 볼지만 확인하면 끝이었다.
입력량이 많은 편이라 읽는 방법은 처음부터 `stdin` 으로 잡아 두었다.
