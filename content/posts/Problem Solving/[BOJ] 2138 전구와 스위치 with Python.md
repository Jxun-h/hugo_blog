---
author: ["Jxun-h"]
title: "[BOJ] 2138 전구와 스위치 with Python"
date: "2026-12-18 11:46:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2138" target="_blank">BOJ 2138 전구와 스위치</a>

<br>

### 💡 조건

1.  **N개** (2 ≤ N ≤ 100,000)의 전구와 스위치가 일렬로 놓여 있으며, 현재 상태와 목표 상태가 `0/1` 문자열로 주어진다.

2.  `i` 번 스위치를 누르면 `i-1, i, i+1` 번 전구의 상태가 반전된다. (양 끝 스위치는 인접한 2개만 반전)

3.  목표 상태를 만들기 위한 **최소 스위치 횟수**를 출력하고, 불가능하면 `-1` 을 출력한다.

4.  **그리디 알고리즘 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
000
010
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  왼쪽부터 차례로 진행할 때 `i - 1` 번 전구의 상태를 마지막으로 바꿀 수 있는 스위치는 **오직 `i` 번 스위치뿐**이다.  
    따라서 0번 스위치를 누를지 말지(`press_first`)만 정하면 `1` 번부터 `n - 1` 번 스위치의 동작은 모두 강제된다.

2.  `simulate(press_first)` 에서 `arr` 의 복사본 `state` 를 만들고, `press_first` 가 참이면 0번·1번 전구를 반전시키고 `cnt = 1` 로 시작한다.

3.  `i = 1` 부터 `n - 1` 까지 `state[i - 1] != goal[i - 1]` 이면 `i` 번 스위치를 눌러 `i - 1`, `i`, 그리고 범위 안이라면 `i + 1` 전구를 XOR(`^= 1`)로 반전한다.

    ```py
    for i in range(1, n):
        if state[i - 1] != goal[i - 1]:
            cnt += 1
            state[i - 1] ^= 1
            state[i] ^= 1
            if i + 1 < n:
                state[i + 1] ^= 1
    ```

4.  `simulate(True)` 와 `simulate(False)` 중 `state == goal` 을 만족하는 최소 횟수를 출력하고, 둘 다 불가능하면 `-1` 을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = list(map(int, stdin.readline().rstrip()))
goal = list(map(int, stdin.readline().rstrip()))

def simulate(press_first):
    state = arr[:] 
    cnt = 0
    
    if press_first:
        state[0] ^= 1
        state[1] ^= 1
        cnt += 1
        
    for i in range(1, n):
        if state[i - 1] != goal[i - 1]:
            cnt += 1
            state[i - 1] ^= 1
            state[i] ^= 1
            if i + 1 < n:
                state[i + 1] ^= 1
                
    return cnt if state == goal else float('inf')

ans = min(simulate(True), simulate(False))

print(ans if ans != float('inf') else -1)
```

<br>

### 💾 느낀점

첫 번째 스위치의 선택 두 가지만 나누면 나머지 모든 스위치가 앞 전구를 맞추기 위해 유일하게 결정된다는 그리디 성질이 핵심이었다.
1505(불 켜기)의 1차원 버전이라 원리가 완전히 맞닿아 있었다.
