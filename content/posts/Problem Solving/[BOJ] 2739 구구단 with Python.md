---
author: ["Jxun-h"]
title: "[BOJ] 2739 구구단 with Python"
date: "2026-12-15 17:52:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2739" target="_blank">BOJ 2739 구구단</a>

<br>

### 💡 조건

1.  N을 입력받아 **구구단 N단**을 출력한다.

2.  `N * 1 = N` 부터 `N * 9 = ...` 까지 출력 형식에 맞춰 찍는다.

3.  N은 1 이상 9 이하이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
```

#### 실행결과 1

```py
2 * 1 = 2
2 * 2 = 4
2 * 3 = 6
2 * 4 = 8
2 * 5 = 10
2 * 6 = 12
2 * 7 = 14
2 * 8 = 16
2 * 9 = 18
```

<br>

### ⌨️ 문제 풀이

1.  1부터 9까지 돌면서 **형식에 맞춰** 한 줄씩 출력한다.

2.  곱하기 기호와 등호 사이의 빈칸까지 예제와 같아야 하므로 `format` 으로 자리를 맞췄다.

    ```py
    print('{} * {} = {}'.format(n, i, n * i))
    ```

3.  `range(1, 10)` 으로 1부터 9까지 돈다. 9가 포함되도록 끝을 10으로 둔다.

4.  f-string 으로 써도 같지만, 형식 문자열을 그대로 두는 쪽이 출력 모양을 확인하기 좋았다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
n = int(stdin.readline())
for i in range(1, 10):
    print('{} * {} = {}'.format(n, i, n * i))
```

<br>

### 💾 느낀점

출력 형식이 정해진 문제라 계산보다 문자열을 맞추는 쪽에 신경이 갔다.
빈칸 하나가 틀려도 오답이 되므로 예제와 눈으로 맞춰 보는 과정이 필요했다.
