---
author: ["Jxun-h"]
title: "[BOJ] 1461 도서관 with Python"
date: "2026-12-08 10:22:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1461" target="_blank">BOJ 1461 도서관</a>

<br>

### 💡 조건

1.  세준이는 현재 **0에 있고** 사람들이 마구 놓은 책도 전부 0에 있다.

2.  각 책들의 원래 위치가 주어질 때, 책을 모두 제자리에 놔둘 때 드는 **최소 걸음 수**를 구한다.

3.  한 걸음에 좌표 1칸씩 가며, 책의 원래 위치는 정수 좌표다.

4.  책을 모두 제자리에 놔둔 후에는 **다시 0으로 돌아올 필요는 없다.**

5.  세준이는 한 번에 **최대 M권**의 책을 들 수 있다.

6.  첫째 줄에 책의 개수 N과 한 번에 들 수 있는 개수 M이 주어진다. 둘 다 50 이하의 자연수다.

7.  책의 위치는 0이 아니며 절댓값은 10,000 이하의 정수다.

8.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 2
-37 2 -6 -39 -29 11 -28
```

#### 실행결과 1

```py
131
```

#### 예제 2

```py
8 3
-18 -9 -4 50 22 -26 40 -45
```

#### 실행결과 2

```py
158
```

#### 예제 3

```py
6 2
3 4 5 6 11 -1
```

#### 실행결과 3

```py
29
```

#### 예제 4

```py
1 50
1
```

#### 실행결과 4

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  한 번 나갔다 오는 왕복 비용은 **그 묶음에서 가장 먼 책의 거리 × 2** 다.  
    가는 길에 가까운 책들을 다 내려놓으면 되기 때문이다.

2.  그러니 **먼 책들끼리 M권씩 묶는 것**이 이득이다. 가까운 책을 먼 책에 끼워 넣으면 공짜로 처리된다.

3.  양수 쪽과 음수 쪽은 방향이 달라 같이 묶을 수 없다. **따로 나눈다.**

    ```py
    plus.append(k) if k > 0 else minus.append(abs(k))
    ```

4.  각각 정렬한 뒤 **먼 쪽부터 M권씩 끊으면서 각 묶음의 대표(가장 먼 거리)** 를 모은다.

    ```py
    data = plus.pop()
    if cnt == 0:
        count.append(data)
    cnt += 1
    ```

5.  `cnt` 가 0일 때가 묶음의 첫 책, 즉 그 묶음에서 가장 먼 책이다. 그 거리만 기록한다.

6.  `cnt` 가 M이 되면 0으로 되돌려 다음 묶음을 시작한다.

7.  마지막에 **가장 먼 한 번은 돌아올 필요가 없으므로** 왕복이 아니라 편도다.

    ```py
    count.sort()
    answer = count.pop()
    answer += sum(count) * 2
    ```

8.  그래서 가장 큰 값 하나를 빼고 나머지만 2배로 더한다.

9.  N이 50이라 정렬과 반복이 모두 가볍다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
arr = list(map(int, stdin.readline().split()))
plus, minus, count = [], [], []

for k in arr:
    plus.append(k) if k > 0 else minus.append(abs(k))

plus.sort()
minus.sort()

cnt = 0
while plus:
    if cnt == m:
        cnt = 0

    data = plus.pop()
    if cnt == 0:
        count.append(data)
    cnt += 1

cnt = 0
while minus:
    if cnt == m:
        cnt = 0

    data = minus.pop()
    if cnt == 0:
        count.append(data)
    cnt += 1

count.sort()

answer = count.pop()
answer += sum(count) * 2

print(answer)
```

<br>

### 💾 느낀점

1.  **"마지막 한 번만 편도"** 라는 조건이 답을 바꾸는 핵심이었다.  
    가장 먼 곳을 마지막에 가는 게 가장 이득이다.

2.  양수와 음수를 나눠서 따로 묶는다는 것도 당연하지만 놓치기 쉽다.  
    한쪽으로 갔다가 반대쪽으로 가는 건 손해다.

3.  먼 책부터 M권씩 끊는 그리디는 교환 논증으로 쉽게 설명된다.  
    가까운 책을 먼 묶음에 넣어도 추가 비용이 없다.

4.  `pop()` 으로 뒤에서 꺼내면서 묶는 방식이라 정렬 방향을 헷갈리기 쉬웠다.  
    오름차순으로 정렬하고 뒤에서 꺼내면 먼 것부터 나온다.
