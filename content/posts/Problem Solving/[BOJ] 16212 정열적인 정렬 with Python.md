---
author: ["Jxun-h"]
title: "[BOJ] 16212 정열적인 정렬 with Python"
date: "2026-12-09 09:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16212" target="_blank">BOJ 16212 정열적인 정렬</a>

<br>

### 💡 조건

1.  길이 N인 수열을 **오름차순으로 정렬**해 공백으로 구분해 출력한다.

2.  N은 500,000 이하이고 각 원소의 절댓값은 200만 이하이다.

3.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6
14 5 8 7 1 10
```

#### 실행결과 1

```py
1 5 7 8 10 14
```

<br>

### ⌨️ 문제 풀이

1.  입력이 한 줄로 들어오고 출력도 한 줄이라 할 일이 거의 없다.

    ```py
    arr = list(map(int, stdin.readline().split()))
    print(*sorted(arr))
    ```

2.  `print(*리스트)` 는 원소를 풀어서 **공백으로 구분해** 한 번에 찍어 준다.
    반복문으로 하나씩 찍는 것보다 훨씬 빠르다.

3.  50만 개 입력도 0.3초 안쪽이었다. 입력이 한 줄이라 읽는 비용도 작다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
n = int(stdin.readline())
arr = list(map(int, stdin.readline().split()))
print(*sorted(arr))
```

<br>

### 💾 느낀점

문제 제목만 재미있고 내용은 정렬 한 줄이었다.
출력을 한 번에 내보내는 습관이 이런 문제에서 그대로 성능이 된다.
