---
author: ["Jxun-h"]
title: "[BOJ] 16637 괄호 추가하기 with Python"
date: "2026-12-10 09:40:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16637" target="_blank">BOJ 16637 괄호 추가하기</a>

<br>

### 💡 조건

1.  길이 N인 수식이 주어진다. (1 ≤ N ≤ 19, N은 홀수)

2.  수식은 0~9 사이의 정수와 `+`, `-`, `*` 로 이루어지고, **연산자 우선순위는 모두 같아** 왼쪽부터 계산한다.

3.  괄호를 추가할 수 있지만 **괄호 안에는 연산자가 하나만** 들어가야 하고, **중첩은 불가능**하다.

4.  괄호를 적절히 넣어 만들 수 있는 **결과의 최댓값**을 출력한다.

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9
3+8*7-9*2
```

#### 실행결과 1

```py
136
```

#### 예제 2

```py
5
8*3+5
```

#### 실행결과 2

```py
64
```

#### 예제 3

```py
7
8*3+5+2
```

#### 실행결과 3

```py
66
```

#### 예제 4

```py
19
1*2+3*4*5-6*7*8*9*0
```

#### 실행결과 4

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  괄호를 넣는 방법이 많지 않으므로 **모든 경우를 따라가 보는** 방식으로 풀었다.

2.  수와 연산자를 따로 모아 두고, 연산자를 앞에서부터 하나씩 처리한다.

    ```py
    for e in expression:
        nums.append(e) if e.isdigit() else op.append(e)
    ```

3.  각 자리에서 선택지는 둘이다. **그냥 계산하고 한 칸 가거나**, **다음 두 수를 괄호로 묶고 두 칸 가거나.**

    ```py
    first = str(eval(sub_total + op[idx] + nums[idx + 1]))
    dfs(idx + 1, first)
    ```

4.  괄호를 쓰는 쪽은 다음 연산을 먼저 계산한 뒤 지금까지의 값과 합친다. 연산자를 두 개 쓰므로 인덱스를 2 늘린다.

5.  중첩 괄호를 쓸 수 없다는 조건이 바로 이 "두 칸 건너뛰기" 로 표현된다.

6.  연산자를 모두 쓰면 그때의 값으로 최댓값을 갱신한다.

7.  연산자가 최대 9개라 경우의 수가 수백 가지 정도에 그친다.

<br>

### 🖥 소스 코드

```py
from math import inf
from sys import stdin


def dfs(idx, sub_total):
    global answer

    if idx == len(op):
        answer = max(answer, int(sub_total))
        return

    # (3 + 8) * 7 - 9 * 2 부터 시작.
    first = str(eval(sub_total + op[idx] + nums[idx + 1]))
    dfs(idx + 1, first)

    if idx + 1 < len(op):
        # 3 + (8 * 7) - 9 * 2 부터 시작
        second = str(eval(nums[idx + 1] + op[idx + 1] + nums[idx + 2]))
        second = str(eval(sub_total + op[idx] + second))
        # op를 2개 소모했으므로 idx + 2
        dfs(idx + 2, second)


n = int(stdin.readline())
expression = stdin.readline().rstrip()
nums, op = [], []
answer = -inf

for e in expression:
    nums.append(e) if e.isdigit() else op.append(e)

dfs(0, nums[0])
print(answer)
```

<br>

### 💾 느낀점

괄호를 넣는 규칙이 까다로워 보였는데, "지금 연산자를 묶을까 말까" 두 갈래로만 보면 되는 문제였다.
중첩이 안 된다는 조건이 탐색을 단순하게 만들어 준 셈이고, 그 조건을 인덱스 이동으로 옮기는 것이 핵심이었다.
