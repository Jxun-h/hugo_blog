---
author: ["Jxun-h"]
title: "[BOJ] 10214 Baseball with Python"
date: "2026-12-09 10:58:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10214" target="_blank">BOJ 10214 Baseball</a>

<br>

### 💡 조건

1.  야구 경기 **9회**의 양 팀 득점이 한 줄에 하나씩 주어진다.

2.  연세대가 이기면 `Yonsei`, 고려대가 이기면 `Korea`, 비기면 `Draw` 를 출력한다.

3.  각 회의 득점은 0 이상 9 이하다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
1 0
0 0
0 0
0 0
0 0
0 0
0 0
0 0
0 0
```

#### 실행결과 1

```py
Yonsei
```

<br>

### ⌨️ 문제 풀이

1.  회차별 점수를 모두 더해 **합계를 비교**하면 된다.

2.  테스트 케이스마다 두 합계를 0으로 되돌리고 시작한다.
    이 초기화를 빠뜨리면 앞 경기의 점수가 섞인다.

    ```py
    y, k = 0, 0
    for __ in range(9):
        a, b = map(int, stdin.readline().split())
        y += a
        k += b
    ```

3.  회차가 9로 고정돼 있어 반복 횟수를 그대로 적으면 된다.

4.  합계를 비교해 세 경우 중 하나를 출력한다.

5.  중간 점수는 필요 없으므로 따로 저장해 두지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    y, k = 0, 0
    for __ in range(9):
        a, b = map(int, stdin.readline().split())
        y += a
        k += b
    if y > k:
        print("Yonsei")
    elif k > y:
        print('Korea')
    else:
        print('Draw')
```

<br>

### 💾 느낀점

회차별 기록이 주어지지만 묻는 것은 합계뿐이라, 읽으면서 바로 더하면 끝났다.
테스트 케이스가 여러 개인 문제에서 누적 변수를 매번 비우는 것은 이제 거의 습관이 됐다.
