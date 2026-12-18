---
author: ["Jxun-h"]
title: "[BOJ] 22966 가장 쉬운 문제를 찾는 문제 with Python"
date: "2026-12-18 09:58:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/22966" target="_blank">BOJ 22966 가장 쉬운 문제를 찾는 문제</a>

<br>

### 💡 조건

1.  문제의 개수 **N** (1 ≤ N ≤ 4)과 각 문제의 **제목** 및 **난이도**가 주어진다.

2.  난이도는 숫자가 클수록 어렵고 모두 서로 다르다.

3.  **가장 쉬운 문제(난이도가 가장 작은 문제)의 제목**을 출력한다.

4.  **구현, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
ABCDE 4
BCDEF 2
CDEFG 3
```

#### 실행결과 1

```py
BCDEF
```

<br>

### ⌨️ 문제 풀이

1.  문제 수 `n` 만큼 `(제목, int(난이도))` 튜플을 리스트 `arr` 에 저장한다.

    ```py
    for i in range(n):
        a, b = stdin.readline().rstrip().split()
        arr.append((a, int(b)))
    ```

2.  난이도(`x[1]`)를 기준으로 오름차순 정렬한다.

    ```py
    arr.sort(key=lambda x: x[1])
    print(arr[0][0])
    ```

3.  가장 앞에 위치한 `arr[0][0]` 의 제목을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = []
for i in range(n):
    a, b = stdin.readline().rstrip().split()
    arr.append((a, int(b)))

arr.sort(key=lambda x: x[1])
print(arr[0][0])
```

<br>

### 💾 느낀점

제목과 난이도를 쌍으로 묶어 난이도 기준 정렬하면 바로 답이 나오는 문제였다.
난이도를 문자열이 아닌 정수로 변환해 비교하는 부분만 챙기면 실수할 일이 없다.
