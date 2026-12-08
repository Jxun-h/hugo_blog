---
author: ["Jxun-h"]
title: "[BOJ] 15661 링크와 스타트 with Python"
date: "2026-12-08 09:18:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15661" target="_blank">BOJ 15661 링크와 스타트</a>

<br>

### 💡 조건

1.  N명을 **스타트 팀과 링크 팀**으로 나누려고 한다.  
    **두 팀의 인원이 같을 필요는 없지만 모든 사람은 둘 중 한 팀에 속해야** 하고, **각 팀은 적어도 한 명**이어야 한다.

2.  능력치 **Sᵢⱼ** 는 i번 사람과 j번 사람이 같은 팀에 속했을 때 팀에 더해지는 능력치다.

3.  팀의 능력치는 팀에 속한 모든 쌍에 대해 **Sᵢⱼ 와 Sⱼᵢ 를 더한 값**이다.

4.  첫째 줄에 N(4 ≤ N ≤ 20)이 주어지고, 둘째 줄부터 N개의 줄에 S가 주어진다.

5.  첫째 줄에 **두 팀의 능력치 차이의 최솟값**을 출력한다.

6.  **백트래킹, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
0 1 2 3
4 0 5 6
7 1 0 2
3 4 5 0
```

#### 실행결과 1

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  앞선 「스타트와 링크」와 다른 점은 **팀 인원이 같지 않아도 된다**는 것이다.  
    그래서 **크기 1부터 N-1까지** 모든 조합을 봐야 한다.

    ```py
    for i in range(1, n):
        for team in list(set(combinations(teams, i))):
    ```

2.  크기 0과 N은 제외한다. 한 팀이 비면 안 되기 때문이다.

3.  전체 경우의 수는 2²⁰ 에서 양 끝을 뺀 약 100만 가지다. N이 20이라 이것도 전수조사가 가능하다.

4.  `ability` 를 1-인덱스로 만들어 두면 사람 번호를 그대로 인덱스로 쓸 수 있다.

5.  팀 점수는 **팀원 두 명을 고르는 모든 쌍**에 대해 양방향을 더한다.

    ```py
    for j in range(i):
        for k in range(j + 1, i):
            link_point += ability[link[j]][link[k]]
            link_point += ability[link[k]][link[j]]
    ```

6.  `j < k` 로 쌍을 한 번만 고르고, 안에서 양쪽 방향을 둘 다 더하는 방식이다.

7.  팀원이 한 명뿐이면 쌍이 없어 점수가 0이다. 반복이 돌지 않으므로 자동으로 처리된다.

8.  차이가 0이면 더 작아질 수 없으므로 거기서 `break` 로 끊는다.

9.  조합 수가 많아 보이지만 100만 가지에 팀 크기가 20을 넘지 않아 실제로는 금방 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from itertools import combinations

n = int(stdin.readline())
ability = [[0] * (n + 1) for _ in range(n + 1)]
teams = [x for x in range(1, n + 1)]
for i in range(1, n + 1):
    data = list(map(int, stdin.readline().split()))
    for j in range(1, n + 1):
        ability[i][j] = data[j - 1]

ans = int(1e9)
for i in range(1, n):
    for team in list(set(combinations(teams, i))):
        link = team
        start = list(set(teams) - set(link))

        link_point = 0
        if i != 0:
            for j in range(i):
                for k in range(j + 1, i):
                    link_point += ability[link[j]][link[k]]
                    link_point += ability[link[k]][link[j]]

        start_point = 0
        if n - i != 1:
            for j in range(n - i):
                for k in range(j + 1, n - i):
                    start_point += ability[start[j]][start[k]]
                    start_point += ability[start[k]][start[j]]

        ans = min(ans, abs(start_point - link_point))
        if ans == 0:
            break

print(ans)
```

<br>

### 💾 느낀점

1.  **"인원이 같지 않아도 된다"** 한 줄 때문에 경우의 수가 18만에서 100만으로 늘었다.  
    조건 한 줄이 탐색 범위를 얼마나 바꾸는지 잘 보여 주는 문제였다.

2.  크기별로 조합을 따로 도는 것과 비트마스크로 2²⁰ 을 도는 것이 같은 일이다.  
    비트마스크가 더 짧았겠지만 조합 쪽이 읽기 편했다.

3.  팀원이 한 명일 때 점수가 0이라는 걸 따로 처리하지 않아도 됐다.  
    반복문이 안 돌면 저절로 0이다.

4.  차이가 0이면 끊는 조건을 넣었는데 안쪽 반복만 빠져나온다.  
    제대로 끊으려면 플래그가 필요한데, 어차피 끝까지 돌아도 시간이 남아서 그대로 뒀다.
