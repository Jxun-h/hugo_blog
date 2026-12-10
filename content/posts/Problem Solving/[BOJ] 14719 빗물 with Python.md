---
author: ["Jxun-h"]
title: "[BOJ] 14719 빗물 with Python"
date: "2026-12-10 09:18:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14719" target="_blank">BOJ 14719 빗물</a>

<br>

### 💡 조건

1.  2차원 세계의 세로 길이 H와 가로 길이 W가 주어진다. (1 ≤ H, W ≤ 500)

2.  맨 왼쪽부터 차례로 **블록이 쌓인 높이**가 W개 주어진다. 높이는 0 이상 H 이하다.

3.  비가 충분히 올 때 **고이는 빗물의 총량**을 출력한다.

4.  블록 내부에 빈 공간은 없고 바닥은 막혀 있다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 4
3 0 1 4
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
4 8
3 1 2 3 4 1 1 2
```

#### 실행결과 2

```py
5
```

#### 예제 3

```py
3 5
0 0 0 2 0
```

#### 실행결과 3

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  한 칸에 고이는 물의 높이는 **그 칸의 왼쪽 최고 높이와 오른쪽 최고 높이 중 낮은 쪽**까지다.
    양쪽 벽 중 낮은 쪽을 넘으면 물이 흘러나가기 때문이다.

2.  칸마다 왼쪽 구간과 오른쪽 구간의 최댓값을 구한다.

    ```py
    left = max(data[:i + 1])
    right = max(data[i:])
    low = min(left, right)
    ```

3.  그 높이에서 자기 블록 높이를 빼면 그 칸에 고인 물의 양이 된다.

    ```py
    answer += abs(data[i] - low)
    ```

4.  자기 자신을 양쪽 구간에 포함시켰기 때문에 `low` 가 자기 높이보다 작아지는 일은 없다.

5.  칸마다 양쪽을 다시 훑으므로 W가 500일 때도 전체가 25만 번 정도라 부담이 없다.

6.  미리 왼쪽·오른쪽 최댓값 배열을 만들어 두면 한 번만 훑고 끝나지만, 이 범위에서는 차이가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
h, w = map(int, stdin.readline().split())


def solution(h, w):
    answer = 0
    data = list(map(int, stdin.readline().split()))
    for i in range(w):
        left = max(data[:i + 1])
        right = max(data[i:])

        low = min(left, right)

        answer += abs(data[i] - low)
    return answer


print(solution(h, w))
```

<br>

### 💾 느낀점

칸마다 독립적으로 생각하면 되는 문제였고, "양쪽 벽 중 낮은 쪽까지 찬다"는 한 문장이 풀이의 전부였다.
구간 최댓값을 매번 구하는 방식이라 범위가 커지면 미리 계산해 두는 쪽으로 바꿔야 할 것이다.
