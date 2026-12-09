---
author: ["Jxun-h"]
title: "[BOJ] 1235 학생 번호 with Python"
date: "2026-12-09 09:18:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "해시를 사용한 집합과 맵", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1235" target="_blank">BOJ 1235 학생 번호</a>

<br>

### 💡 조건

1.  학생 번호는 0~9로 이루어진 문자열이고, 모든 학생의 번호는 **서로 다르며 길이가 같다.**

2.  **뒤에서 k자리만 남겨도** 모든 번호가 서로 다르게 되는 **최소의 k**를 구한다.

3.  N은 2 이상 1,000 이하이고 번호의 길이는 100 이하이다.

4.  **문자열, 해시 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1212345
1212356
0033445
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  k를 1부터 늘려 가며 **뒤 k자리가 전부 다른지** 확인하면 된다.
    번호 길이가 100 이하라 끝까지 돌려도 부담이 없다.

2.  겹치는지 보는 것이므로 사전(또는 집합)에 넣으면서 확인한다.
    이미 있는 값이 나오면 그 k는 실패다.

    ```py
    data = nums[j][-i:]
    if data in res:
        break
    else:
        res[data] = 1
    ```

3.  넣은 개수가 N과 같으면 전부 다르다는 뜻이므로 그 k를 출력하고 멈춘다.

4.  전체 길이로 자르면 원래 번호 그대로라 **반드시 성공**한다. 답이 없는 경우는 없다.

5.  `nums[j][-i:]` 는 뒤에서 i글자를 떼어 내는 슬라이싱이다. 음수 인덱스가 그대로 "뒤에서부터"가 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit


n = int(stdin.readline())
nums = []
for _ in range(n):
    nums.append(stdin.readline().rstrip())

for i in range(1, len(nums[0]) + 1):
    res = {}
    for j in range(n):
        data = nums[j][-i:]
        if data in res:
            break
        else:
            res[data] = 1

    if len(res) == n:
        print(i)
        break
```

<br>

### 💾 느낀점

"뒤에서 k자리"라는 조건이 음수 슬라이싱과 정확히 맞아떨어져서 코드가 짧아졌다.
작은 k부터 올려 보면 처음 성공한 값이 곧 최소라는 점도 깔끔했다.
