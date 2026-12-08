---
author: ["Jxun-h"]
title: "[BOJ] 12015 가장 긴 증가하는 부분 수열 2 with Python"
date: "2026-12-08 09:48:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "DP", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12015" target="_blank">BOJ 12015 가장 긴 증가하는 부분 수열 2</a>

<br>

### 💡 조건

1.  수열 A가 주어졌을 때 **가장 긴 증가하는 부분 수열**을 구한다.

2.  예를 들어 A = {10, 20, 10, 30, 20, 50} 인 경우 가장 긴 증가하는 부분 수열은 **{10, 20, 30, 50}** 이고 길이는 4이다.

3.  첫째 줄에 수열 A의 크기 N (1 ≤ N ≤ 1,000,000)이 주어진다.

4.  둘째 줄에 수열 A를 이루고 있는 Aᵢ 가 주어진다. (1 ≤ Aᵢ ≤ 1,000,000)

5.  첫째 줄에 **가장 긴 증가하는 부분 수열의 길이**를 출력한다.

6.  **이분 탐색, DP 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6
10 20 10 30 20 50
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  N이 **100만**이다. O(N²) DP 는 1조 번이라 절대 안 된다.  
    **O(N log N) LIS** 가 필요하다.

2.  `dp` 는 LIS 자체가 아니라 **"길이가 k인 증가 수열의 마지막 값 중 최솟값"** 을 담는 배열이다.

3.  새 값이 `dp` 의 마지막보다 크면 LIS 가 길어진 것이므로 뒤에 붙인다.

    ```py
    if dp[-1] < i:
        dp.append(i)
    ```

4.  그렇지 않으면 **그 값으로 바꿔 끼울 자리**를 `bisect_left` 로 찾는다.

    ```py
    dp[bisect_left(dp, i)] = i
    ```

5.  바꿔 끼워도 길이는 변하지 않지만, 그 길이의 마지막 값이 작아져 **나중에 더 길게 이어 붙일 여지**가 생긴다.

6.  `dp` 의 내용은 실제 LIS 가 아니다. 하지만 **길이는 항상 정확**하다.

7.  이 문제는 길이만 묻기 때문에 `len(dp)` 를 출력하면 끝이다.

8.  실제 수열을 복원하려면 각 원소가 들어간 위치를 따로 기록해 역추적해야 한다. 그건 다른 문제의 몫이다.

9.  `bisect_left` 를 쓰므로 **같은 값은 길이를 늘리지 않는다.** 엄밀히 증가하는 수열이 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from bisect import bisect_left

n = int(stdin.readline().strip())
dp = []
data = list(map(int, stdin.readline().split()))
dp.append(data[0])
for i in data[1:]:
    if dp[-1] < i:
        dp.append(i)
    else:
        dp[bisect_left(dp, i)] = i

print(len(dp))
```

<br>

### 💾 느낀점

1.  **O(N log N) LIS 의 표준형**이라 코드가 아주 짧다.  
    대신 왜 되는지를 설명하는 게 훨씬 어렵다.

2.  `dp` 가 실제 LIS 가 아니라는 사실을 받아들이는 데 시간이 걸렸다.  
    "길이별 최소 마지막 값"이라고 이름을 붙여 두니 이해가 됐다.

3.  N이 100만이라 입력 처리도 신경 써야 한다.  
    `stdin.readline` 과 `split` 한 번으로 끝내는 게 중요했다.

4.  11053(N²)과 12015(N log N)가 같은 문제의 크기만 다른 버전이다.  
    범위를 보고 풀이를 고르는 연습으로 좋은 짝이었다.
