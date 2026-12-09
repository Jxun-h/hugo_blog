---
author: ["Jxun-h"]
title: "[BOJ] 11549 Identifying tea with Python"
date: "2026-12-09 17:05:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11549" target="_blank">BOJ 11549 Identifying tea</a>

<br>

### 💡 조건

1.  첫 줄에 실제 차의 종류 T가 주어진다. (1 ≤ T ≤ 4)

2.  둘째 줄에 참가자 다섯 명의 답 A, B, C, D, E가 주어진다. (1 ≤ A, B, C, D, E ≤ 4)

3.  **정답을 맞힌 참가자의 수**를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
1 2 3 2 1
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
3
4 1 1 2 1
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  답 다섯 개 중 **T와 같은 값이 몇 개인지** 세면 된다.

2.  `collections.Counter` 로 값별 개수를 한 번에 센 뒤 T에 해당하는 개수를 꺼냈다.

    ```py
    from collections import Counter as cc
    print(cc(arr)[n])
    ```

3.  `Counter` 는 없는 키를 물어도 예외 없이 0을 돌려주므로, 아무도 못 맞힌 경우를 따로 처리하지 않아도 된다.

4.  `arr.count(n)` 으로도 같은 답이 나오지만, 값별 개수를 한 번에 보고 싶을 때는 `Counter` 가 편하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import Counter as cc

n = int(stdin.readline().rstrip())

arr = list(map(int, stdin.readline().rstrip().split()))
print(cc(arr)[n])
```

<br>

### 💾 느낀점

개수를 세는 문제라 `Counter` 를 썼는데, 없는 키에 0을 돌려주는 성질 덕분에 예외 처리가 아예 빠졌다.
다섯 개뿐이라 어떤 방법을 써도 되지만, 기본 자료구조의 성질을 확인하는 데는 좋은 문제였다.
