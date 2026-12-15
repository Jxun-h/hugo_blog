---
author: ["Jxun-h"]
title: "[BOJ] 9295 주사위 with Python"
date: "2026-12-15 18:50:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9295" target="_blank">BOJ 9295 주사위</a>

<br>

### 💡 조건

1.  테스트 케이스마다 주사위를 두 번 던져 나온 **두 수**가 주어진다.

2.  두 수의 합을 `Case N: 합` 형식으로 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1 2
1 3
3 5
2 6
3 4
```

#### 실행결과 1

```py
Case 1: 3
Case 2: 4
Case 3: 8
Case 4: 8
Case 5: 7
```

<br>

### ⌨️ 문제 풀이

1.  두 수를 더하는 것이 전부이고, 출력 형식에 **테스트 케이스 번호**가 들어간다.

2.  반복 변수는 0부터 시작하므로 **1을 더해** 번호로 썼다.

    ```py
    print("Case {}: {}".format(step + 1, sum(...)))
    ```

3.  합은 `sum` 으로 한 번에 구했다.

4.  `Case` 다음의 콜론과 빈칸까지 형식 그대로 맞춰야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

t = int(stdin.readline().rstrip())

for step in range(t):
    print("Case {}: {}".format(step + 1, sum(list(map(int, stdin.readline().rstrip().split())))))
```

<br>

### 💾 느낀점

계산보다 출력 형식이 전부인 문제라, 번호를 1부터 세는 부분만 확인하면 끝났다.
`Case N:` 형식은 영어권 대회 문제에서 자주 나와서 익혀 두면 편하다.
