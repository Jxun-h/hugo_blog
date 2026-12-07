---
author: ["Jxun-h"]
title: "[BOJ] 1039 교환 with Python"
date: "2026-12-07 16:05:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1039" target="_blank">BOJ 1039 교환</a>

<br>

### 💡 조건

1.  0으로 시작하지 않는 정수 N이 주어진다. M을 N의 자릿수라고 했을 때 다음 연산을 **K번** 수행한다.

2.  1 ≤ i < j ≤ M 인 i와 j를 고른 뒤 **i번 위치의 숫자와 j번 위치의 숫자를 바꾼다.**  
    이때 바꾼 수가 **0으로 시작하면 안 된다.**

3.  위의 연산을 K번 했을 때 나올 수 있는 수의 **최댓값**을 구한다.

4.  N은 1,000,000보다 작거나 같은 자연수이고, K는 10보다 작거나 같은 자연수이다.

5.  연산을 K번 할 수 없으면 **-1** 을 출력한다.

6.  **BFS, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
16375 1
```

#### 실행결과 1

```py
76315
```

#### 예제 2

```py
132 3
```

#### 실행결과 2

```py
312
```

#### 예제 3

```py
432 1
```

#### 실행결과 3

```py
423
```

#### 예제 4

```py
90 4
```

#### 실행결과 4

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  "K번을 **정확히** 채워야 한다"가 이 문제의 함정이다.  
    중간에 더 큰 수가 나와도 그게 답이 아니라, **K번째 단계에 도달한 수들 중** 최댓값이 답이다.

2.  그래서 단계를 하나씩 끊어서 돌린다.  
    `bfs()` 한 번이 **교환 1회**에 해당하고, 바깥에서 `while k` 로 K번 부른다.

    ```py
    while k:
        ans = bfs()
        k -= 1
    ```

3.  `bfs()` 안에서는 들어올 때의 큐 길이 `qlen` 을 먼저 재어 둔다.  
    이렇게 해야 이번 단계에 들어 있던 수들만 꺼내고, 새로 넣은 수들은 다음 단계로 넘어간다.

    ```py
    qlen = len(q)
    while qlen:
        ...
        qlen -= 1
    ```

4.  바꿀 자리 쌍은 매번 만들 필요가 없어서 `combinations` 로 `d` 에 미리 담아 둔다.  
    자릿수가 최대 7이라 쌍은 21개뿐이다.

5.  한 수에서 쌍을 하나씩 적용해 보고, `s[0]` 이 `'0'` 이면 0으로 시작하는 수라 건너뛴다.

6.  같은 단계 안에서 같은 수가 여러 번 나올 수 있으므로 집합 `c` 로 걸러 준다.  
    이 집합은 **단계마다 새로 만든다.** 단계가 다르면 같은 수라도 다시 봐야 하기 때문이다.

7.  `ans` 는 그 단계에서 만들어진 수 중 최댓값으로 갱신한다.

8.  어느 단계에서 만들 수 있는 수가 하나도 없으면 큐가 비어 `ans` 가 0으로 남는다.  
    `90 4` 처럼 한 번 바꾸면 반드시 0으로 시작하게 되는 경우가 여기 걸려 -1 이 나온다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from itertools import combinations
import sys, copy

input = sys.stdin.readline

def bfs():
    c = set()
    ans = 0
    qlen = len(q)
    while qlen:
        x = q.popleft()
        l = list(str(x))
        for i, j in d:
            s = copy.deepcopy(l)
            temp_i, temp_j = s[i], s[j]
            s[i], s[j] = temp_j, temp_i
            if s[0] == '0':
                continue
            nx = int(''.join(s))
            if nx not in c:
                ans = max(ans, nx)
                c.add(nx)
                q.append(nx)
        qlen -= 1
    return ans

n, k = map(int, input().split())
item = [i for i in range(len(str(n)))]
d = list(combinations(item, 2))
q = deque()
q.append(n)

ans = 0
while k:
    ans = bfs()
    k -= 1
if not ans:
    print(-1)
else:
    print(ans)
```

<br>

### 💾 느낀점

1.  BFS 를 **단계별로 끊어 쓰는** 패턴을 처음 제대로 써 본 문제였다.  
    큐 길이를 미리 재어 두고 그만큼만 꺼내는 방식이 이렇게 유용할 줄 몰랐다.

2.  방문 집합을 단계마다 새로 만들어야 한다는 걸 놓쳐서 한참 헤맸다.  
    교환 횟수가 달라지면 같은 수라도 다른 상태라는 걸 늦게 깨달았다.

3.  `K번 이하`가 아니라 `정확히 K번`이라는 조건이 문제를 완전히 다르게 만든다.  
    이런 문장은 그냥 넘기지 말고 꼭 짚고 가야겠다.

4.  자릿수가 7뿐이라 상태 수가 많지 않아 다행이었다.  
    조건이 조금만 컸어도 전혀 다른 접근이 필요했을 것 같다.
