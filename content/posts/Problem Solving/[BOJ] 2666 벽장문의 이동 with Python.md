---
author: ["Jxun-h"]
title: "[BOJ] 2666 벽장문의 이동 with Python"
date: "2026-12-07 15:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "백트래킹", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2666" target="_blank">BOJ 2666 벽장문의 이동</a>

<br>

### 💡 조건

1.  n개의 같은 크기의 벽장이 일렬로 붙어 있고 **벽장의 문은 n-2개**만 있다.  
    즉 **열려 있는 벽장은 항상 2개**다.

2.  한 벽장 앞에 있는 문은 **이웃 벽장이 열려 있다면** 그쪽으로 한 칸씩 움직일 수 있다.

3.  **사용할 벽장의 순서**가 주어질 때, 벽장문을 이동하는 **최소 이동 횟수**를 구하는 문제.

4.  첫 줄에 벽장의 개수(3 < n ≤ 20), 둘째 줄에 열려 있는 두 벽장의 번호,  
    셋째 줄에 사용할 벽장 순서의 길이(최대 20), 그 다음 줄부터 벽장 번호가 하나씩 주어진다.

5.  **DP, 백트래킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
7
2 5
4
3
1
6
5
```

#### 실행결과

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  어떤 벽장을 쓰려면 그 자리가 **열려 있어야** 한다.  
    지금 열려 있는 칸 중 하나를 **쓰려는 칸까지 끌고 오면** 되는데,  
    문을 한 칸씩 미는 횟수는 결국 **두 칸 사이의 거리**와 같다.

2.  열려 있는 칸은 항상 2개뿐이다.  
    그래서 매번 **왼쪽 열린 칸을 쓸지, 오른쪽 열린 칸을 쓸지** 두 갈래만 생긴다.  
    사용할 순서가 최대 20개이므로 가지 수는 2<sup>20</sup> 정도이고, 전부 따라가 볼 수 있다.

3.  벽장 상태를 리스트로 들고 다닌다. 열려 있으면 0, 문이 있으면 1로 둔다.

    ```py
    door = [0 if i == a or i == b else 1 for i in range(n+1)]
    ```

4.  `go(x, cnt, a)` 는 **x번째로 사용할 벽장까지 처리했을 때의 상태**를 들고 재귀로 들어간다.  
    쓰려는 칸 `cur` 를 기준으로 **왼쪽으로 한 번, 오른쪽으로 한 번** 훑으며 열린 칸을 찾고,  
    그 칸과 `cur` 의 상태를 바꾼 뒤 거리만큼 비용을 더해 다음으로 넘긴다.

    ```py
    tmp[i], tmp[cur] = tmp[cur], tmp[i]
    go(x+1, cnt+abs(cur-i), tmp)
    ```

5.  상태를 바꿀 때는 **복사본을 만들어 넘긴다.**  
    같은 리스트를 그대로 넘기면 다른 가지에서 바꾼 결과가 섞여 버린다.

6.  사용할 벽장을 전부 처리했으면 그때까지의 비용을 최솟값과 비교한다.  
    처음 값은 충분히 큰 수로 두어 어떤 결과든 한 번은 갱신되게 했다.

7.  쓰려는 칸이 **이미 열려 있으면** 거리 0으로 자기 자신을 고르게 되어 비용이 늘지 않는다.  
    따로 처리하지 않아도 자연스럽게 맞는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
a, b = map(int, stdin.readline().split())
m = int(stdin.readline())
ans = 2147000000
flow = [-1]
door = [0 if i == a or i == b else 1 for i in range(n+1)]
for _ in range(m):
    flow.append(int(stdin.readline()))


def go(x, cnt, a):
    global ans
    
    if x == m+1:
        ans = min(ans, cnt)
        return
    
    cur = flow[x]
    
    for i in range(cur, 0, -1):
        if a[i] == 0:
            tmp = a[:]
            tmp[i], tmp[cur] = tmp[cur], tmp[i]
            go(x+1, cnt+abs(cur-i), tmp)
    
    for i in range(cur, n+1):
        if a[i] == 0:
            tmp = a[:]
            tmp[i], tmp[cur] = tmp[cur], tmp[i]
            go(x+1, cnt+abs(cur-i), tmp)


go(1, 0, door)
print(ans)
```

<br>

### 💾 느낀점

1.  **열린 칸이 두 개뿐**이라는 조건이 이 문제를 풀 수 있게 만들어 준다.  
    선택지가 매번 둘뿐이라 전부 따라가도 감당이 된다.

2.  문을 한 칸씩 미는 과정을 그대로 흉내 내려다가 복잡해졌는데,  
    **결국 거리만큼 밀면 된다**는 걸 깨닫고 나서 코드가 훨씬 짧아졌다.

3.  재귀로 상태를 넘길 때 복사를 빼먹으면 다른 가지의 결과가 섞인다.  
    리스트는 값이 아니라 참조로 넘어간다는 걸 다시 한번 확인했다.
