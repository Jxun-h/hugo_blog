---
author: ["Jxun-h"]
title: "[BOJ] 20365 블로그2 with Python"
date: "2026-12-08 19:53:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20365" target="_blank">BOJ 20365 블로그2</a>

<br>

### 💡 조건

1.  N개의 문제를 각각 빨간색(R) 또는 파란색(B)으로 칠한다.

2.  한 번의 작업은 **연속된 구간을 골라 전부 같은 색으로** 칠하는 것이다. 덧칠도 가능하다.

3.  목표 배치를 만들기 위한 **최소 작업 횟수**를 출력한다.

4.  N은 500,000 이하이다.

5.  **그리디 알고리즘, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8
BBRBRBBR
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  먼저 **전체를 한 색으로 한 번에** 칠해 두고, 그 위에 **다른 색 덩어리만** 덧칠하면 된다.
    그러면 작업 수는 `1 + 반대 색 덩어리 수` 가 된다.

2.  그러니 **R 덩어리 수와 B 덩어리 수 중 작은 쪽에 1을 더한 값**이 답이다.
    예제의 `BBRBRBBR` 은 B가 3덩어리, R이 3덩어리라 4가 된다.

3.  코드는 두 경우를 각각 세어 `ans` 에 담고 마지막에 `min` 을 취한다.

4.  덩어리를 셀 때 **문자열 끝에 `'A'` 를 붙여** 둔 것이 요령이다.
    마지막 글자에서도 "다음 글자가 같은 색인가"를 똑같이 물어볼 수 있어 경계 처리가 사라진다.

    ```py
    s = list(stdin.readline().rstrip()) + ['A']
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

ans = [1, 1]
n = int(stdin.readline())
s = list(stdin.readline().rstrip()) + ['A']

for i in range(n):
    if s[i] != 'B':
        ans[0] += 1
        if s[i + 1] == 'R':
            ans[0] -= 1


for i in range(n):
    if s[i] != 'R':
        ans[1] += 1
        if s[i + 1] == 'B':
            ans[1] -= 1


print(min(ans))
```

<br>

### 💾 느낀점

덧칠이 가능하다는 조건이 "바탕색을 먼저 깔아라"로 이어지는 문제였다.
문자열 끝에 더미 문자를 붙여 경계를 없애는 수법은 다른 문제에서도 계속 쓸 것 같다.
