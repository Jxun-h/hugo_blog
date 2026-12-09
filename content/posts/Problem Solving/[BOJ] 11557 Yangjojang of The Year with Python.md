---
author: ["Jxun-h"]
title: "[BOJ] 11557 Yangjojang of The Year with Python"
date: "2026-12-09 09:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11557" target="_blank">BOJ 11557 Yangjojang of The Year</a>

<br>

### 💡 조건

1.  테스트 케이스마다 학교 이름과 술 소비량이 N줄 주어진다.

2.  **소비량이 가장 많은 학교의 이름**을 출력한다.

3.  N은 100 이하, 이름은 20자 이하, 소비량은 0 이상 10,000,000 이하이다.
    같은 테스트 케이스 안에서 **소비량이 같은 학교는 없다.**

4.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3
Yonsei 10
Korea 10000000
Ewha 20
2
Yonsei 1
Korea 10000000
```

#### 실행결과 1

```py
Korea
Korea
```

<br>

### ⌨️ 문제 풀이

1.  최댓값 하나만 찾으면 되므로 정렬까지 갈 것도 없이 **훑으면서 갱신**하면 된다.

2.  코드는 학교별 소비량을 사전에 담은 뒤 최댓값을 찾는다.

    ```py
    for key, item in univ.items():
        if item > ans[1]:
            ans = [key, item]
    ```

3.  소비량이 같은 학교가 없다고 했으므로 **최댓값이 유일**하다.
    동점 처리를 고민할 필요가 없다.

4.  소비량이 0일 수 있는데, `ans` 의 초깃값이 0이라도
    `>` 비교에서 첫 학교가 바로 들어오지 않을까 걱정할 필요는 없다 — 전부 0이면 어느 쪽이든 답이 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    univ = {}
    for n in range(int(stdin.readline())):
        name, ea = stdin.readline().rstrip().split()
        if name not in univ:
            univ[name] = int(ea)
        else:
            univ[name] += int(ea)

    ans = ['', 0]

    for key, item in univ.items():
        if item > ans[1]:
            ans = [key, item]

    print(ans[0])
```

<br>

### 💾 느낀점

문제 설명이 재미있어서 기억에 남았지만 하는 일은 최댓값 찾기 하나였다.
"같은 값은 없다"는 단서가 동점 처리를 없애 준 덕에 짧게 끝났다.
