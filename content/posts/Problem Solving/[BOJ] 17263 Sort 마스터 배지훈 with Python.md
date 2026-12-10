---
author: ["Jxun-h"]
title: "[BOJ] 17263 Sort 마스터 배지훈 with Python"
date: "2026-12-10 09:52:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17263" target="_blank">BOJ 17263 Sort 마스터 배지훈</a>

<br>

### 💡 조건

1.  N과 N개의 정수가 주어진다. (1 ≤ N ≤ 500,000, 0 ≤ A[i] ≤ 10<sup>9</sup>)

2.  배열을 **오름차순으로 정렬했을 때의 마지막 원소**를 출력한다.

3.  **구현, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
3 2 1
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  오름차순으로 정렬했을 때 마지막 값은 곧 **최댓값**이다.

2.  그래서 정렬할 필요 없이 `max` 하나면 된다.

    ```py
    print(max(list(map(int, stdin.readline().split()))))
    ```

3.  정렬은 N log N 이지만 최댓값을 찾는 것은 한 번 훑는 것으로 끝난다.

4.  N이 50만까지라 입력은 `stdin.readline` 으로 받았다.

5.  첫 줄의 N은 읽어 두기만 하고 쓰지 않는다. `split()` 이 개수를 알아서 맞춰 준다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
print(max(list(map(int, stdin.readline().split()))))
```

<br>

### 💾 느낀점

문제가 "정렬한 뒤의 마지막 원소" 라고 돌려 말했을 뿐, 묻는 것은 최댓값이었다.
문장을 그대로 코드로 옮기기 전에 무엇을 묻는지 한 번 바꿔 생각해 보는 편이 빨랐다.
