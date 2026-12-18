---
author: ["Jxun-h"]
title: "[BOJ] 27433 팩토리얼 2 with Python"
date: "2026-12-18 11:27:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/27433" target="_blank">BOJ 27433 팩토리얼 2</a>

<br>

### 💡 조건

1.  정수 **N** (0 ≤ N ≤ 20)이 주어진다.

2.  **N!** (N 팩토리얼)을 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
```

#### 실행결과 1

```py
3628800
```

#### 예제 2

```py
0
```

#### 실행결과 2

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  `math.factorial` 함수를 `fa` 로 가져와 입력받은 정수에 바로 적용해 출력한다.

    ```py
    from math import factorial as fa

    print(fa(int(stdin.readline())))
    ```

2.  `0! = 1` 도 `math.factorial(0)` 이 정확히 `1` 을 반환하므로 별도 예외 처리가 필요 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from math import factorial as fa

print(fa(int(stdin.readline())))
```

<br>

### 💾 느낀점

20!은 32비트 정수 범위를 넘지만 파이썬의 큰 정수와 `math.factorial` 덕분에 한 줄로 깔끔하게 끝났다.
0!에 대한 처리까지 표준 라이브러리가 그대로 맡아 주어 간결했다.
