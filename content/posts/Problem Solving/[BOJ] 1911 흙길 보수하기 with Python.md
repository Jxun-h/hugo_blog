---
author: ["Jxun-h"]
title: "[BOJ] 1911 흙길 보수하기 with Python"
date: "2026-12-08 10:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1911" target="_blank">BOJ 1911 흙길 보수하기</a>

<br>

### 💡 조건

1.  비밀길 위에 **N(1 ≤ N ≤ 10,000)개의 물웅덩이**가 생겼다.

2.  **길이가 L(1 ≤ L ≤ 1,000,000)인 널빤지**들을 충분히 가지고 있어서 이들로 물웅덩이들을 모두 덮으려고 한다.

3.  첫째 줄에 두 정수 N과 L이 들어온다.

4.  둘째 줄부터 N개의 줄에 웅덩이의 **시작 위치와 끝 위치**가 주어진다. 각 위치는 0 이상 1,000,000,000 이하의 정수다.

5.  **입력으로 주어지는 웅덩이는 겹치지 않는다.**

6.  첫째 줄에 필요한 **널빤지의 최소 개수**를 출력한다.

7.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 3
1 6
13 17
8 12
```

#### 실행결과 1

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  웅덩이를 **시작 위치 기준으로 정렬**한 뒤 **왼쪽부터 차례로 덮어 나간다.**

2.  널빤지는 자를 수 없으므로, 아직 안 덮인 가장 왼쪽 지점에서 널빤지를 시작하는 것이 최적이다.

3.  이미 깐 널빤지가 어디까지 덮고 있는지를 `pre_time` 으로 들고 다닌다.

4.  웅덩이의 시작이 이미 덮인 구간 안이면 **덮이지 않은 지점부터** 시작하도록 당긴다.

    ```py
    if s <= pre_time:
        s = pre_time + 1
        if e <= s:
            continue
    ```

5.  그 웅덩이를 다 덮으려면 **남은 길이를 L로 나눈 올림만큼** 널빤지가 필요하다.

    ```py
    current_cnt = math.ceil((e-s) / l)
    answer += current_cnt
    ```

6.  널빤지를 깔고 나면 덮인 끝을 갱신한다.

    ```py
    pre_time = max(pre_time, s + current_cnt * l - 1)
    ```

7.  웅덩이가 겹치지 않으므로 앞에서부터 한 번만 훑으면 된다.

8.  N이 1만이라 정렬 한 번과 한 바퀴면 끝난다.

9.  좌표가 10억까지 가지만 개수만 세므로 범위 걱정은 없다.

<br>

### 🖥 소스 코드

```py
import math
from sys import stdin

n, l = map(int, stdin.readline().split())
arr = []

for _ in range(n):
    data = tuple(map(int, stdin.readline().split()))
    arr.append(data)

arr.sort()
answer = 0
pre_time = 0

for s, e in arr:
    if s <= pre_time:
        s = pre_time + 1

        if e <= s:
            continue

    current_cnt = math.ceil((e-s) / l)
    answer += current_cnt
    pre_time = max(pre_time, s + current_cnt * l - 1)
    
print(answer)
```

<br>

### 💾 느낀점

1.  **왼쪽부터 안 덮인 지점에서 널빤지를 시작**한다는 그리디 자체는 단순했다.  
    어려운 건 이미 덮인 부분과 겹치는 경계를 맞추는 쪽이었다.

2.  `ceil((e-s)/l)` 로 한 웅덩이에 필요한 개수를 한 번에 구하는 게 깔끔했다.  
    한 칸씩 세면 좌표가 10억이라 돌지 않는다.

3.  `pre_time` 을 "마지막으로 덮인 좌표"로 둘지 "그 다음 좌표"로 둘지 헷갈려서 한참 맞춰 봤다.  
    경계를 한 번 정하면 그 뒤로는 일관되게 써야 한다.

4.  웅덩이가 겹치지 않는다는 조건이 없었으면 병합 전처리가 먼저 필요했을 것이다.
