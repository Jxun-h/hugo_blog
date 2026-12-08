---
author: ["Jxun-h"]
title: "[BOJ] 17124 두 개의 배열 with Python"
date: "2026-12-08 09:52:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17124" target="_blank">BOJ 17124 두 개의 배열</a>

<br>

### 💡 조건

1.  배열 A와 B가 주어진다. 두 배열은 각각 **서로 다른 양의 정수**들을 담고 있다.

2.  배열 C는 **C[i] = A[i]와 가장 가까운 B의 원소**로 정의된다.  
    가장 가까운 것이 여럿이면 **작은 값**을 고른다.

3.  배열 C의 **모든 원소의 합**을 출력한다.

4.  첫 줄에 테스트 케이스의 수 T (1 ≤ T ≤ 10)가 주어진다.

5.  각 테스트 케이스는 n과 m (1 ≤ n, m ≤ 10⁶), 그리고 A의 n개, B의 m개 정수로 이루어진다.  
    각 값은 1 이상 10⁹ 이하이다.

6.  **이분 탐색, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
4 3
20 5 14 9
16 8 12
3 4
16 8 12
20 5 14 9
3 3
1 2 3
2 3 4
```

#### 실행결과 1

```py
44
37
7
```

<br>

### ⌨️ 문제 풀이

1.  A의 각 원소마다 B에서 가장 가까운 값을 찾아야 한다.  
    B를 **정렬해 두고 이분 탐색**하면 원소마다 log m 이면 된다.

    ```py
    b.sort()
    ```

2.  `bisect_left(b, std)` 는 **`std` 이상인 첫 원소의 위치**를 돌려준다.

3.  가장 가까운 값은 **그 위치의 값** 또는 **바로 앞의 값** 둘 중 하나다.  
    정렬되어 있으므로 더 멀리 볼 필요가 없다.

4.  두 후보의 거리를 재서 가까운 쪽을 고른다. **같으면 작은 쪽**이므로 앞의 값을 고른다.

    ```py
    t1, t2 = abs(b[idx - 1] - std),  abs(b[idx] - std)
    if t1 <= t2:
        temp = b[idx - 1]
    elif t1 > t2:
        temp = b[idx]
    ```

5.  `t1 <= t2` 에서 **등호가 앞쪽에 붙어 있는 것**이 "같으면 작은 값" 조건을 처리한다.

6.  경계를 따로 봐야 한다. `idx` 가 0이면 앞의 값이 없고, `m` 이면 뒤의 값이 없다.

    ```py
    if idx == m:
        temp = b[idx-1]
    else:
        temp = b[idx]
    ```

7.  고른 값을 `ans` 에 더해 나가고, 테스트 케이스마다 합을 출력한다.

8.  n과 m이 각각 100만이라 정렬이 m log m, 질의가 n log m 이다.  
    테스트 케이스가 10개라 입력량이 상당하다.

9.  `bisect` 를 쓰면 이분 탐색을 직접 짤 필요가 없어 경계 실수가 줄어든다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from bisect import bisect_left

for _ in range(int(stdin.readline())):
    n, m = map(int, stdin.readline().split())
    a = list(map(int, stdin.readline().split()))
    b = list(map(int, stdin.readline().split()))
    b.sort()
    ans = 0

    for i in range(n):
        std = a[i]
        idx = bisect_left(b, std)
        temp = 0

        if 0 < idx < m:
            t1, t2 = abs(b[idx - 1] - std),  abs(b[idx] - std)
            if t1 <= t2:
                temp = b[idx - 1]
            elif t1 > t2:
                temp = b[idx]
        else:
            if idx == m:
                temp = b[idx-1]
            else:
                temp = b[idx]

        ans += temp

    print(ans)
```

<br>

### 💾 느낀점

1.  **"가장 가까운 값"은 이분 탐색 결과와 그 앞 하나만 보면 된다**는 게 핵심이었다.  
    정렬된 배열의 성질을 쓰는 전형적인 방법이다.

2.  동점일 때 작은 값을 고르라는 조건을 `<=` 하나로 처리할 수 있어서 깔끔했다.  
    부등호 방향을 잘못 쓰면 바로 틀린다.

3.  경계 처리가 제일 귀찮았다. `idx` 가 0 또는 m 인 경우를 따로 빼야 한다.  
    양 끝에 아주 크고 작은 값을 넣어 두면 분기를 없앨 수 있었을 것 같다.

4.  입력이 1,000만 개 단위라 알고리즘보다 입력 읽는 속도가 더 신경 쓰였다.
