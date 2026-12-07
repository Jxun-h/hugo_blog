---
author: ["Jxun-h"]
title: "[BOJ] 14226 이모티콘 with Python"
date: "2026-12-07 18:18:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14226" target="_blank">BOJ 14226 이모티콘</a>

<br>

### 💡 조건

1.  영선이는 이미 화면에 **이모티콘 1개**를 입력했다. 이제 다음 3가지 연산만 사용해서 이모티콘을 S개 만들려고 한다.

2.  **화면에 있는 이모티콘을 모두 복사**해서 클립보드에 저장한다.

3.  **클립보드에 있는 모든 이모티콘을 화면에 붙여넣기** 한다.

4.  **화면에 있는 이모티콘 중 하나를 삭제**한다.

5.  모든 연산은 **1초**가 걸린다. 클립보드에 복사하면 이전 내용은 덮어쓰기가 되고, 일부만 복사하거나 붙여넣을 수는 없다.

6.  첫째 줄에 S (2 ≤ S ≤ 1000)가 주어진다.

7.  이모티콘을 S개 만들기 위해 필요한 **시간의 최솟값**을 출력한다.

8.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
4
```

#### 실행결과 2

```py
4
```

#### 예제 3

```py
6
```

#### 실행결과 3

```py
5
```

#### 예제 4

```py
18
```

#### 실행결과 4

```py
8
```

<br>

### ⌨️ 문제 풀이

1.  화면의 개수만으로는 상태가 부족하다. **클립보드에 몇 개가 들어 있는지**에 따라 다음에 할 수 있는 일이 달라진다.  
    그래서 상태를 `(화면, 클립보드)` 두 개로 잡는다.

2.  연산이 전부 1초씩이라 BFS 로 풀 수 있지만, 여기서는 우선순위 큐를 써서 **시간이 작은 것부터** 꺼냈다.

    ```py
    heapq.heappush(q, (0, 1, 0))
    ```

3.  시작 상태는 화면 1개, 클립보드 0개, 0초다.

4.  꺼낸 상태의 화면이 `n` 과 같으면 그때의 `time` 이 답이다.

5.  할 수 있는 일은 세 가지다.  
    **복사**는 `(time + 1, emoji, emoji)` — 화면은 그대로, 클립보드가 화면 개수가 된다.

    ```py
    heapq.heappush(q, (time + 1, emoji, emoji))
    ```

6.  **붙여넣기**는 `(time + 1, emoji + clipboard, clipboard)` — 화면에 클립보드만큼 더해진다.  
    클립보드가 0이면 아무것도 안 더해지는 셈이라 따로 막지 않아도 손해만 볼 뿐이다.

7.  **삭제**는 `(time + 1, emoji - 1, clipboard)` — 화면이 하나 줄어든다.

8.  `visited` 에는 **시간까지 포함한 상태**를 넣어 같은 조합을 같은 시각에 두 번 넣지 않도록 막는다.

9.  S가 1000이라도 답이 20초 근처라 탐색이 금방 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import heapq


def solve(n):
    q = []
    heapq.heappush(q, (0, 1, 0))
    visited = set()

    while q:
        time, emoji, clipboard = heapq.heappop(q)

        if emoji == n:
            return time
        
        if (time + 1, emoji, emoji) not in visited:
            heapq.heappush(q, (time + 1, emoji, emoji))
            visited.add((time + 1, emoji, emoji))

        if (time + 1, emoji + clipboard, clipboard) not in visited:
            heapq.heappush(q, (time + 1, emoji + clipboard, clipboard))
            visited.add((time + 1, emoji + clipboard, clipboard))

        if (time + 1, emoji - 1, clipboard) not in visited:
            heapq.heappush(q, (time + 1, emoji - 1, clipboard))
            visited.add((time + 1, emoji - 1, clipboard))


print(solve(int(stdin.readline())))
```

<br>

### 💾 느낀점

1.  **상태를 무엇으로 잡을 것인가**가 전부인 문제였다.  
    화면 개수만 보고 BFS 를 돌리려다가 붙여넣기를 어떻게 표현할지 막혀서 한참 돌아갔다.

2.  "복사 한 번 하고 붙여넣기를 여러 번"이라는 흐름이 상태 두 개로 자연스럽게 표현된다는 게 신기했다.

3.  삭제 연산이 있어서 **화면 개수가 줄어들 수도 있다**는 점이 까다로웠다.  
    목표보다 많이 만들어 놓고 깎아 내는 게 더 빠른 경우가 실제로 있다.

4.  연산 비용이 전부 같으니 그냥 큐를 써도 되는데 우선순위 큐를 썼다.  
    습관처럼 `heapq` 를 꺼내 쓴 건데, 여기서는 필요 없는 비용이었다.
