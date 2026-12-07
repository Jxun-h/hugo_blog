---
author: ["Jxun-h"]
title: "[BOJ] 1006 습격자 초라기 with Python"
date: "2026-12-07 12:40:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1006" target="_blank">BOJ 1006 습격자 초라기</a>

<br>

### 💡 조건

1.  원타곤의 건물은 **도넛 형태**이며, 구역은 안쪽 원과 바깥쪽 원 두 줄로 나뉘어 있다.  
    안쪽이 1 ~ N번, 바깥쪽이 N+1 ~ 2N번 구역이다.

2.  한 특수소대는 **침투한 구역 외에 인접한 한 구역 더** 침투할 수 있다.  
    즉 한 소대는 한 개 혹은 두 개의 구역을 커버할 수 있다.  
    같은 경계를 공유하면 인접한 것으로, 1구역은 2, 8, 9 구역과 인접하다.

3.  각 구역은 **하나의 소대로만** 커버해야 한다.

4.  한 특수소대가 커버하는 구역의 **적들의 합은 소대원 수 W 보다 작거나 같아야** 한다.

5.  모든 구역을 커버하기 위해 침투시켜야 할 **특수 소대의 최소 개수**를 구하는 문제.

6.  첫째 줄에 테스트 케이스의 개수 T, 각 테스트 케이스의 첫째 줄에 N과 W가 주어진다.  
    (1 ≤ N ≤ 10000, 1 ≤ W ≤ 10000)  
    각 구역에 배치된 적의 수는 1 이상이고 W 이하이다.

7.  **DP 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
1
8 100
70 60 55 43 57 60 44 50
58 40 47 90 45 52 80 40
```

#### 실행결과

```py
11
```

<br>

### ⌨️ 문제 풀이

1.  구역이 2N개이고 한 소대는 **한 구역 또는 두 구역**을 맡는다.  
    두 구역을 맡는 소대가 하나 생길 때마다 필요한 소대가 하나씩 줄어들기 때문에,  
    **소대 수의 최소 = 2N - (두 구역을 묶은 쌍의 최대 개수)** 가 된다.  
    즉 최소화 문제가 **쌍을 최대한 많이 만드는 문제**로 바뀐다.

2.  만들 수 있는 쌍은 세 가지뿐이다.
    -   세로: `a[i]` 와 `b[i]` — 안쪽과 바깥쪽 같은 열
    -   안쪽 가로: `a[i]` 와 `a[i+1]`
    -   바깥쪽 가로: `b[i]` 와 `b[i+1]`

    각각 적의 수 합이 W 이하일 때만 묶을 수 있다. (`i+1` 은 N으로 나눈 나머지)

3.  열을 왼쪽부터 보면서 DP를 한다.  
    `dp[i][s]` 의 `s` 는 **i번째 열에서 이미 앞 열과 묶여버린 칸**이 무엇인지를 나타낸다.
    -   0: 둘 다 비어 있음 / 1: 안쪽이 묶임 / 2: 바깥쪽이 묶임 / 3: 둘 다 묶임

4.  각 열에서 할 수 있는 선택은 아래와 같고, 묶을 때마다 쌍의 개수를 더해준다.
    -   아무것도 안 묶는다 → 다음 상태 0
    -   세로로 묶는다 (둘 다 비어 있고 합이 W 이하) → +1, 다음 상태 0
    -   안쪽만 다음 열로 늘린다 → +1, 다음 상태 1
    -   바깥쪽만 다음 열로 늘린다 → +1, 다음 상태 2
    -   둘 다 다음 열로 늘린다 → +2, 다음 상태 3

5.  문제는 **도넛이라서 마지막 열과 첫 열이 이어져 있다**는 점이다.  
    그냥 일자로 DP를 돌리면 이 연결을 놓친다.  
    그래서 **이음새를 네 가지 경우로 나눠서** 각각 DP를 돌리고 가장 좋은 값을 고른다.
    -   이음새로 아무것도 안 넘어감 → 0번 상태로 시작, 마지막 열도 늘리지 않음
    -   안쪽만 넘어감 → 1번 상태로 시작, 마지막 열은 안쪽만 늘림
    -   바깥쪽만 넘어감 → 2번 상태로 시작, 마지막 열은 바깥쪽만 늘림
    -   둘 다 넘어감 → 3번 상태로 시작, 마지막 열은 둘 다 늘림

    시작 상태를 미리 묶인 것으로 두면 **같은 쌍을 두 번 세는 일을 막을 수 있다.**

6.  N이 1이면 가로로 묶을 상대가 자기 자신뿐이라 가로 쌍이 없다.  
    세로로 묶을 수 있으면 1, 아니면 2를 바로 출력하도록 따로 처리했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def solve(n, w, a, b):
    if n == 1:
        return 1 if a[0] + b[0] <= w else 2

    inner = [a[i] + a[(i + 1) % n] <= w for i in range(n)]
    outer = [b[i] + b[(i + 1) % n] <= w for i in range(n)]
    vert = [a[i] + b[i] <= w for i in range(n)]

    NEG = -10 ** 9

    def run(start_state, final_mode):
        # final_mode: 0 이음 없음, 1 안쪽만, 2 바깥쪽만, 3 둘 다
        dp = [NEG] * 4
        dp[start_state] = 0
        for i in range(n):
            nd = [NEG] * 4
            last = (i == n - 1)
            for s in range(4):
                if dp[s] == NEG:
                    continue
                cur = dp[s]
                t_free = not (s & 1)
                b_free = not (s & 2)

                if last:
                    if final_mode == 0:
                        if t_free and b_free and vert[i]:
                            nd[0] = max(nd[0], cur + 1)
                        nd[0] = max(nd[0], cur)
                    elif final_mode == 1:
                        if t_free and inner[i]:
                            nd[1] = max(nd[1], cur + 1)
                    elif final_mode == 2:
                        if b_free and outer[i]:
                            nd[2] = max(nd[2], cur + 1)
                    else:
                        if t_free and b_free and inner[i] and outer[i]:
                            nd[3] = max(nd[3], cur + 2)
                    continue

                nd[0] = max(nd[0], cur)
                if t_free and b_free and vert[i]:
                    nd[0] = max(nd[0], cur + 1)
                if t_free and inner[i]:
                    nd[1] = max(nd[1], cur + 1)
                if b_free and outer[i]:
                    nd[2] = max(nd[2], cur + 1)
                if t_free and b_free and inner[i] and outer[i]:
                    nd[3] = max(nd[3], cur + 2)
            dp = nd
        return dp[final_mode]

    best = run(0, 0)
    if inner[n - 1]:
        best = max(best, run(1, 1))
    if outer[n - 1]:
        best = max(best, run(2, 2))
    if inner[n - 1] and outer[n - 1]:
        best = max(best, run(3, 3))
    return 2 * n - best


data = stdin.read().split()
t = int(data[0])
idx = 1
out = []
for _ in range(t):
    n, w = int(data[idx]), int(data[idx + 1])
    idx += 2
    a = list(map(int, data[idx:idx + n])); idx += n
    b = list(map(int, data[idx:idx + n])); idx += n
    out.append(solve(n, w, a, b))

print('\n'.join(map(str, out)))
```

<br>

### 💾 느낀점

1.  **"최소 소대 수"를 "최대 쌍 개수"로 뒤집은 것**이 이 문제의 시작이었다.  
    그대로 최소화를 세려고 하면 상태가 복잡해지는데, 뒤집고 나니 평범한 DP가 됐다.

2.  원형이라는 조건 하나 때문에 난이도가 확 올라가는 문제였다.  
    이음새를 경우로 나눠 **시작 상태를 미리 묶인 것으로 두는 방법**은 원형 DP에서 계속 쓸 수 있을 것 같다.

3.  N이 1일 때를 빼먹으면 가로로 자기 자신과 묶어버려서 답이 1 작게 나온다.  
    작은 입력을 손으로 몇 개 만들어보고 나서야 찾을 수 있었다.
