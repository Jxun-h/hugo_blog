---
author: ["Jxun-h"]
title: "[BOJ] 14222 배열과 연산 with Python"
date: "2026-12-08 19:28:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14222" target="_blank">BOJ 14222 배열과 연산</a>

<br>

### 💡 조건

1.  배열 A의 수 하나를 골라 **K를 더하는** 연산을 원하는 만큼 쓸 수 있다.

2.  연산을 적용해 **1부터 N까지의 수가 하나씩** 있는 배열을 만들 수 있으면 1, 없으면 0을 출력한다.

3.  N은 50 이하, K는 10 이하이고 A의 원소는 50 이하의 자연수이다.

4.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 3
1 2 4 3
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
2 5
2 2
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
8 1
1 1 1 1 1 1 1 1
```

#### 실행결과 3

```py
1
```

#### 예제 4

```py
5 2
5 3 3 2 1
```

#### 실행결과 4

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  각 수는 K씩 **올라갈 수만 있고 내려올 수는 없다.**
    그러니 작은 수부터 보면서 갈 수 있는 가장 가까운 자리를 채우면 된다.

2.  `nums` 에 1부터 N까지를 넣어 두고 `sorted(arr)` 를 돌면서 자리를 하나씩 지운다.

3.  자기 자신이 아직 남아 있으면 그 자리를 그대로 쓴다.

    ```py
    if i in nums:
        nums.remove(i)
    ```

4.  없으면 K씩 더해 가며 비어 있는 자리를 찾는다.
    남은 자리의 최댓값을 넘어가면 더 볼 것이 없으므로 포기한다.

    ```py
    while 1:
        temp += k
        if temp in nums:
            flag = True
            break

        if temp > max(nums):
            break
    ```

5.  전부 돌고 나서 `nums` 가 비어 있으면 1, 하나라도 남아 있으면 0이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, k = map(int, stdin.readline().split())
nums = [x for x in range(1, n + 1)]
arr = list(map(int, stdin.readline().split()))


for i in sorted(arr):
    if i in nums:
        nums.remove(i)

    else:
        flag = False
        temp = i
        while 1:
            temp += k
            if temp in nums:
                flag = True
                break

            if temp > max(nums):
                break

        if flag:
            nums.remove(temp)

print(0 if nums else 1)
```

<br>

### 💾 느낀점

"올라갈 수만 있다"는 제약이 정렬 순서를 그대로 정해 주는 문제였다.
자리를 채우는 쪽에서 생각하니 조건이 단순해졌다.
