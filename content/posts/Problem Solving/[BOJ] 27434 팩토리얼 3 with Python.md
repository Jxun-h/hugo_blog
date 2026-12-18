---
author: ["Jxun-h"]
title: "[BOJ] 27434 팩토리얼 3 with Python"
date: "2026-12-18 11:27:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "임의 정밀도 / 큰 수 연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/27434" target="_blank">BOJ 27434 팩토리얼 3</a>

<br>

### 💡 조건

1.  정수 **N** (0 ≤ N ≤ 100,000)이 주어진다.

2.  **N!** (N 팩토리얼)을 출력한다.

3.  **수학, 임의 정밀도 / 큰 수 연산 유형의 문제**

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

1.  결과를 저장할 변수 `ans = 1` 로 초기화하고 정수 `n` 을 입력받는다.  
    `n` 이 `0` 또는 `1` 이면 `0! = 1! = 1` 이므로 초기값 `1` 이 그대로 답이 된다.

2.  `n > 1` 인 경우 `2` 부터 `n` 까지 순회하며 `ans *= x` 로 차례로 곱해 나간다.

    ```py
    ans = 1
    n = int(stdin.readline())
    if n > 1:
        for x in range(2, n + 1):
            ans *= x

    print(ans)
    ```

3.  파이썬의 임의 정밀도 정수 덕분에 100,000!처럼 자릿수가 매우 큰 결과도 오버플로 없이 계산된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ans = 1
n = int(stdin.readline())
if n > 1:
    for x in range(2, n + 1):
        ans *= x

print(ans)
```

<br>

### 💾 느낀점

N이 최대 100,000이라 일반적인 정수 자료형으로는 담을 수 없는 크기지만 파이썬의 큰 정수 연산으로 단순 반복문으로 처리했다.
`ans = 1` 로 시작하고 `n > 1` 일 때만 곱하도록 두어 `0!` 과 `1!` 도 자연스럽게 해결됐다.
