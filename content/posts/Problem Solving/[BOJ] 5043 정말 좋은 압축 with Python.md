---
author: ["Jxun-h"]
title: "[BOJ] 5043 정말 좋은 압축 with Python"
date: "2026-12-15 20:43:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5043" target="_blank">BOJ 5043 정말 좋은 압축</a>

<br>

### 💡 조건

1.  파일 **N개**를 압축해 **최대 b비트**로 만들 수 있다고 한다.

2.  각 파일은 1,000비트이고 서로 다르다.

3.  그런 압축이 **이론적으로 가능한지** `yes` 또는 `no` 로 출력한다.

4.  N은 10^15 이하, b는 50 이하다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
13 3
```

#### 실행결과 1

```py
yes
```

#### 예제 2

```py
1 0
```

#### 실행결과 2

```py
yes
```

#### 예제 3

```py
31415926535897 40
```

#### 실행결과 3

```py
no
```

<br>

### ⌨️ 문제 풀이

1.  b비트 **이하**로 만들 수 있는 서로 다른 값의 개수는
    0비트부터 b비트까지 모두 더한 **2^(b+1) - 1** 개다.

    ```py
    bit = 1
    for x in range(1, b+1):
        bit += (2 ** x)
    ```

2.  파일이 서로 다르면 압축 결과도 서로 달라야 한다(비둘기집 원리).
    그러니 **N이 그 개수보다 많으면 불가능**하다.

3.  N이 개수 이하면 가능하다고 본다.

    ```py
    if n > bit:
        print('no')
    else:
        print('yes')
    ```

4.  b가 50이면 2^51 정도라 N의 범위인 10^15보다 크다. 두 경우가 모두 나온다.

5.  `(1 << (b+1)) - 1` 로 쓰면 반복 없이 한 번에 구할 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, b = map(int, stdin.readline().rstrip().split())
bit = 1

for x in range(1, b+1):
    bit += (2 ** x)

if n > bit:
    print('no')
else:
    print('yes')
```

<br>

### 💾 느낀점

비둘기집 원리를 숫자로 옮기는 문제라, 셀 수 있는 값의 개수를 정확히 세는 것이 전부였다.
"b비트 이하"이므로 0비트부터 더해야 한다는 점이 틀리기 쉬운 자리였다.
