---
author: ["Jxun-h"]
title: "[BOJ] 2217 로프 with Python"
date: "2026-12-08 10:36:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2217" target="_blank">BOJ 2217 로프</a>

<br>

### 💡 조건

1.  **N(1 ≤ N ≤ 100,000)개의 로프**가 있고 각각 버틸 수 있는 중량이 다르다.

2.  **k개의 로프를 사용하여 중량이 w인 물체를 들어올릴 때**, 각각의 로프에는 **w/k 만큼**의 중량이 걸린다.

3.  이 로프들을 이용하여 **들어올릴 수 있는 물체의 최대 중량**을 구한다.

4.  **모든 로프를 사용해야 할 필요는 없으며** 임의로 몇 개를 골라서 사용해도 된다.

5.  첫째 줄에 정수 N이 주어지고, 다음 N개의 줄에 각 로프가 버틸 수 있는 최대 중량이 주어진다.  
    이 값은 10,000을 넘지 않는 자연수이다.

6.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
10
15
```

#### 실행결과 1

```py
20
```

<br>

### ⌨️ 문제 풀이

1.  로프 k개를 쓰기로 했다면, **버티는 중량이 큰 k개**를 고르는 것이 당연히 이득이다.

2.  그 k개 중 **가장 약한 로프**가 한계를 정하므로, 들 수 있는 무게는 **(k번째로 센 로프의 중량) × k** 다.

3.  그래서 로프를 **내림차순으로 정렬**해 두고 k를 1부터 N까지 돌면서 최댓값을 찾는다.

    ```py
    arr = sorted(arr, reverse=True)
    ```

4.  코드에서는 `idx` 가 k 역할을 한다. k가 1일 때는 가장 센 로프 하나다.

    ```py
    if idx == 1:
        chk = arr[:idx][0]
    else:
        chk = arr[idx-1:idx][0] * idx
    ```

5.  `arr[idx-1]` 이 **k개를 골랐을 때 가장 약한 로프**다. 거기에 k를 곱한 값이 후보다.

6.  지금까지의 최댓값보다 크면 갱신한다.

    ```py
    if weight < chk:
        weight = chk
    idx += 1
    ```

7.  k를 1부터 N까지 전부 보므로 어떤 개수가 최적인지 따로 고민할 필요가 없다.

8.  N이 10만이라 정렬 한 번과 한 바퀴면 끝난다.

9.  `weight` 를 1로 시작해도 되는 이유는 로프 중량이 최소 1이기 때문이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
ipt = stdin.readline
N = int(ipt().rstrip())
arr = []

for x in range(N):
    arr.append(int(ipt().rstrip()))

arr = sorted(arr, reverse=True)

weight = idx = 1

for x in range(len(arr)):
    if idx == 1:
        chk = arr[:idx][0]
    else:
        chk = arr[idx-1:idx][0] * idx
    if weight < chk:
        weight = chk
        idx += 1
    else:
        idx += 1

print(weight, end='')
```

<br>

### 💾 느낀점

1.  **"k개를 쓰면 답은 k번째로 센 로프 × k"** 라는 식을 세우고 나니 끝난 문제였다.  
    k를 전부 돌려 보는 건 N이 10만이라 전혀 부담이 없다.

2.  정렬을 내림차순으로 해 두니 "k개 중 가장 약한 것"이 바로 `arr[k-1]` 이 돼서 편했다.

3.  `arr[:idx][0]` 이나 `arr[idx-1:idx][0]` 처럼 슬라이스로 꺼낸 부분은 그냥 인덱싱이면 충분했다.  
    지금 보면 불필요하게 복잡하다.

4.  모든 로프를 다 쓸 필요가 없다는 조건이 핵심인데, 그 덕분에 k를 자유롭게 고를 수 있다.
