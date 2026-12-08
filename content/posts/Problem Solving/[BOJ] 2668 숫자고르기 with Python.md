---
author: ["Jxun-h"]
title: "[BOJ] 2668 숫자고르기 with Python"
date: "2026-12-08 08:42:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2668" target="_blank">BOJ 2668 숫자고르기</a>

<br>

### 💡 조건

1.  세로 두 줄, 가로로 N개의 칸으로 이루어진 표가 있다.  
    첫째 줄의 각 칸에는 정수 1, 2, …, N이 차례대로 들어 있고 **둘째 줄의 각 칸에는 1 이상 N 이하인 정수**가 들어 있다.

2.  첫째 줄에서 숫자를 적절히 뽑으면, 그 **뽑힌 정수들이 이루는 집합**과 뽑힌 정수들의 **바로 밑 둘째 줄 정수들이 이루는 집합**이 일치한다.

3.  이러한 조건을 만족시키도록 정수들을 뽑되 **최대로 많이 뽑는** 방법을 찾는다.

4.  첫째 줄에 N(1 ≤ N ≤ 100)이 주어지고, 그 다음 줄부터 표의 둘째 줄 정수들이 한 줄에 하나씩 입력된다.

5.  첫째 줄에 뽑힌 정수들의 개수를 출력하고, 그 다음 줄부터 **작은 수부터 큰 수의 순서로 한 줄에 하나씩** 출력한다.

6.  **DFS, 그래프 이론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
3
1
1
5
5
4
6
```

#### 실행결과 1

```py
3
1
3
5
```

<br>

### ⌨️ 문제 풀이

1.  `i → arr[i]` 를 간선으로 보면 **정점마다 나가는 간선이 정확히 하나인 그래프**다.  
    이런 그래프에서 "집합이 일치"한다는 건 결국 **사이클에 속한 정점**을 뜻한다.

2.  사이클 안의 정점만 뽑으면 뽑은 집합과 그 아래 값들의 집합이 같아진다.  
    그러니 모든 사이클의 정점을 전부 모으면 그게 최대다.

3.  `dfs(fir, sec, num)` 은 지금까지 지나온 **위 칸 집합 `fir`** 과 **아래 칸 집합 `sec`** 를 들고 따라간다.

    ```py
    fir.add(num)
    sec.add(arr[num])
    ```

4.  따라가다가 `arr[num]` 이 이미 `fir` 에 있으면 **한 바퀴 돌아온 것**이다.

5.  그때 두 집합이 같으면 사이클을 제대로 한 바퀴 돈 것이므로 `ans` 에 전부 넣는다.

    ```py
    if arr[num] in fir:
        if fir == sec:
            ans.update(fir)
            return 1
        return 0
    ```

6.  두 집합이 다르면 **사이클에 진입하기 전의 꼬리**가 섞인 경우라 버린다.  
    꼬리 정점은 자기를 가리키는 게 없어서 집합이 어긋난다.

7.  아직 `ans` 에 없는 정점만 출발점으로 삼아 돌린다. 이미 사이클로 확정된 정점은 다시 볼 필요가 없다.

8.  마지막에 `ans` 의 크기와 정렬한 값을 출력한다.

9.  N이 100이라 출발점이 100개뿐이고 각 추적도 길어야 100단계라 전부 돌려도 금방이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(10 ** 6)

n = int(stdin.readline())
arr = [0]

for _ in range(n):
    arr.append(int(stdin.readline()))

ans = set()


def dfs(fir, sec, num):
    fir.add(num)
    sec.add(arr[num])
    if arr[num] in fir:
        if fir == sec:
            ans.update(fir)
            return 1
        return 0
    return dfs(fir, sec, arr[num])


for i in range(1, n + 1):
    if i not in ans:
        dfs(set(), set(), i)

print(len(ans))
print(*sorted(ans), sep='\n')
```

<br>

### 💾 느낀점

1.  문제를 읽을 때는 집합을 맞추는 조합 문제처럼 보였는데, **함수 그래프의 사이클 찾기**라는 걸 알고 나니 간단해졌다.

2.  "나가는 간선이 하나뿐"이라는 구조는 반드시 사이클로 수렴한다.  
    이 성질을 알면 왜 사이클만 답이 되는지 바로 설명이 된다.

3.  두 집합을 같이 들고 다니면서 비교하는 방식이 직관적이었다.  
    꼬리가 붙으면 `fir` 에만 있고 `sec` 에는 없는 값이 생겨서 바로 걸러진다.

4.  `ans` 에 이미 들어간 정점을 건너뛰는 조건을 빼도 답은 같지만, 넣어 두니 중복 추적이 줄었다.
