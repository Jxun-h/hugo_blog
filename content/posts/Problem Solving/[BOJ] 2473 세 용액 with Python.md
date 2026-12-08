---
author: ["Jxun-h"]
title: "[BOJ] 2473 세 용액 with Python"
date: "2026-12-08 09:32:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "투 포인터", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2473" target="_blank">BOJ 2473 세 용액</a>

<br>

### 💡 조건

1.  N개의 **용액의 특성값**이 주어진다. 산성 용액은 양수, 알칼리성 용액은 음수다.

2.  서로 다른 **세 용액**을 혼합하면 특성값이 세 특성값의 합이 된다.

3.  **특성값이 0에 가장 가까운** 용액을 만들어내는 세 용액을 찾는다.

4.  첫째 줄에 용액의 수 N(3 ≤ N ≤ 5,000)이 주어지고, 둘째 줄에 특성값이 주어진다.  
    값은 -1,000,000,000 이상 1,000,000,000 이하이며 **정렬되어 있지 않다.**

5.  세 용액의 특성값을 **오름차순으로** 출력하며, 경우가 여러 개면 아무것이나 출력해도 된다.

6.  **이분 탐색, 투 포인터, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
-2 6 -97 -6 98
```

#### 실행결과 1

```py
-97 -2 98
```

#### 예제 2

```py
7
-2 -3 -24 -6 98 100 61
```

#### 실행결과 2

```py
-6 -3 -2
```

<br>

### ⌨️ 문제 풀이

1.  두 용액 문제의 확장판이다. **하나를 고정하고 나머지 둘을 투 포인터로** 찾으면 된다.

2.  입력이 정렬되어 있지 않으므로 **먼저 정렬**한다. 투 포인터의 전제이기 때문이다.

    ```py
    data.sort()
    ```

3.  바깥 반복에서 첫 번째 용액 `m` 을 고정한다. 그 뒤 구간에서 두 포인터를 움직인다.

    ```py
    start, end = i + 1, n - 1
    ```

4.  세 값의 합이 0에 더 가까우면 `ans` 를 갱신한다.

5.  합이 **음수면 더 큰 값이 필요하므로** `start` 를 올리고, **양수면** `end` 를 내린다.

    ```py
    if value < 0:
        start += 1
    elif value > 0:
        end -= 1
    ```

6.  합이 정확히 0이면 더 좋아질 수 없으므로 출력하고 바로 끝낸다.

7.  같은 값이 연속으로 나오면 **같은 결과를 또 계산**하게 되므로 건너뛴다.

    ```py
    if i > 0 and data[i] == data[i - 1]:
        continue
    ```

8.  N이 5,000이라 바깥 N번 × 안쪽 N번 = 2,500만 번이다. 파이썬에서 빠듯하지만 들어간다.

9.  `res` 를 `inf` 로 두고 절댓값으로 비교하므로 첫 계산에서 반드시 갱신된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
data = list(map(int, stdin.readline().split()))
data.sort()

ans, res = [0] * 3, float('inf')

for i in range(n - 2):
    m = data[i]
    if i > 0 and data[i] == data[i - 1]:
        continue

    start, end = i + 1, n - 1
    while start < end:
        value = m + data[start] + data[end]
        if abs(value) < abs(res):
            ans[0], ans[1], ans[2] = m, data[start], data[end]
            res = value

        if value < 0:
            start += 1

        elif value > 0:
            end -= 1

        else:
            print(ans[0], ans[1], ans[2])
            exit()

print(ans[0], ans[1], ans[2])
```

<br>

### 💾 느낀점

1.  **하나를 고정하고 나머지를 투 포인터**로 처리하는 틀은 세 수 합 문제의 표준이다.  
    두 용액을 풀어 봤다면 자연스럽게 이어진다.

2.  N이 5,000이라 O(N²) 가 2,500만 번인데, 파이썬에서는 여유롭지 않다.  
    합이 0인 경우 바로 끝내는 조건이 실제로 큰 도움이 됐다.

3.  정렬이 투 포인터의 전제라는 걸 매번 되새기게 된다.  
    두 용액은 입력이 정렬되어 있었지만 이 문제는 아니다.

4.  `ans` 를 리스트로 들고 다니며 세 값을 따로 넣는 부분이 조금 지저분하다.  
    튜플 하나로 바꿨으면 더 깔끔했을 것 같다.
