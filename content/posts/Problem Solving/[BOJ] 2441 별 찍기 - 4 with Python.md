---
author: ["Jxun-h"]
title: "[BOJ] 2441 별 찍기 - 4 with Python"
date: "2026-12-15 17:35:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2441" target="_blank">BOJ 2441 별 찍기 - 4</a>

<br>

### 💡 조건

1.  첫째 줄에 별 N개, 둘째 줄에 별 N-1개, ..., N번째 줄에 별 1개를 찍는다.

2.  단, 별을 **오른쪽 기준으로 정렬**해야 한다.

3.  N은 1 이상 100 이하이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
*****
 ****
  ***
   **
    *
```

<br>

### ⌨️ 문제 풀이

1.  3번 문제(2440)에 **왼쪽 공백**을 더한 모양이다.

2.  별이 `step` 개인 줄의 앞 공백은 **N - step개**다. 2번 문제와 같은 규칙이다.

    ```py
    for step in range(n, 0, -1):
        print(' '*(n-step) + ('*' * step))
    ```

3.  첫 줄은 공백이 0개, 마지막 줄은 공백이 N-1개가 된다.

4.  공백 수와 별 수를 더하면 어느 줄이든 N이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
for step in range(n, 0, -1):
    print(' '*(n-step) + ('*' * step))
```

<br>

### 💾 느낀점

2번과 3번을 합치면 그대로 나오는 문제라 따로 생각할 것이 없었다.
별 찍기 묶음은 규칙을 식으로 옮기는 연습이라는 게 이쯤에서 분명해졌다.
