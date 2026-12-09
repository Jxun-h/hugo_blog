---
author: ["Jxun-h"]
title: "[BOJ] 15824 너 봄에는 캡사이신이 맛있단다 with Python"
date: "2026-12-09 08:58:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15824" target="_blank">BOJ 15824 너 봄에는 캡사이신이 맛있단다</a>

<br>

### 💡 조건

1.  메뉴 N개의 스코빌 지수가 주어진다. 어떤 조합을 먹을 때의 **주헌고통지수**는
    그 조합에서 **스코빌 지수의 최댓값 - 최솟값**이다.

2.  **모든 조합**에 대해 주헌고통지수를 더한 값을 1,000,000,007로 나눈 나머지를 출력한다.

3.  스코빌 지수는 0 이상 2^31 - 1 이하의 정수다.

4.  **정렬, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
5 2 8
```

#### 실행결과 1

```py
18
```

#### 예제 2

```py
6
1 4 5 5 6 10
```

#### 실행결과 2

```py
307
```

<br>

### ⌨️ 문제 풀이

1.  조합이 2^N개라 하나씩 셀 수는 없다.
    대신 **각 원소가 최댓값이 되는 횟수와 최솟값이 되는 횟수**를 세면 된다.

2.  정렬해 두면 그 횟수가 바로 나온다.
    i번째(0부터 셈) 원소가 **최댓값**인 조합은 자기보다 작은 i개 중 아무거나 고른 경우라 **2^i**개,
    **최솟값**인 조합은 뒤의 N-i-1개 중 고른 경우라 **2^(N-i-1)**개다.

3.  그래서 답은 아래 식이 된다.

    ```py
    for i in range(N):
        answer += arr[i] * (pow(2, i) - pow(2, N - i - 1))
    ```

4.  거듭제곱은 **분할 정복**으로 구한다. 지수를 반으로 접어 가며 곱하므로 로그 시간이다.

    ```py
    half = pow(a, b//2)
    return half * half % MOD if b % 2 == 0 else half * half * a % MOD
    ```

5.  중간 합이 음수가 될 수 있는데, 파이썬의 `%` 는 음수에도 **0 이상의 나머지**를 준다.
    그래서 마지막에 한 번만 씌워도 답이 맞는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
MOD = 1000000007
 
def pow(a, b):
    if b == 0:
        return 1
    if b == 1:
        return a
    
    half = pow(a, b//2)
    return half * half % MOD if b % 2 == 0 else half * half * a % MOD
 
N = int(stdin.readline())
arr = sorted(list(map(int, stdin.readline().split())))
answer = 0
 
for i in range(N):
    answer += arr[i] * (pow(2, i) - pow(2, N - i - 1))
 
print(answer % MOD)
```

<br>

### 💾 느낀점

"모든 조합"을 보고 2^N을 떠올렸다가, **각 원소가 몇 번 최대·최소가 되는지**로 바꾸니 선형으로 내려왔다.
세는 대상을 조합에서 원소로 옮기는 전형적인 전환이었다.
