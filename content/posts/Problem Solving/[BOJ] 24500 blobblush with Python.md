---
author: ["Jxun-h"]
title: "[BOJ] 24500 blobblush with Python"
date: "2026-12-18 10:38:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "비트마스킹", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24500" target="_blank">BOJ 24500 blobblush</a>

<br>

### 💡 조건

1.  1부터 **N** (1 ≤ N ≤ 10¹⁸)까지의 숫자 카드 중 **K장**을 골라 모두 **XOR(⊕)** 한 값이 최대가 되게 한다.

2.  최댓값을 만드는 방법이 여러 개면 **K를 최소화**하고, 그래도 여러 개면 **사전 순으로 가장 앞서는** 조합을 고른다.

3.  첫째 줄에 `K`, 둘째 줄부터 고른 카드 번호를 오름차순으로 한 줄에 하나씩 출력한다.

4.  **그리디 알고리즘, 비트마스킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
```

#### 실행결과 1

```py
1
7
```

<br>

### ⌨️ 문제 풀이

1.  1부터 `N` 까지의 수로 만들 수 있는 가장 큰 XOR 값은 `N` 의 이진수 자릿수만큼 **모든 비트가 1인 수(`2^L - 1`)** 다.

2.  `N` 을 이진 문자열 `binary_n = bin(n)[2:]` 로 바꾸고, 각 비트를 뒤집어 `binary_m` 을 만든다.  
    앞쪽의 연속된 `'1'` 은 뒤집으면 선행 `'0'` 이 되므로 `binary_m == '' and i == '1'` 구간은 건너뛴다.

    ```py
    for i in binary_n:
        if binary_m == '' and i == '1':
            pass
        elif i == '0':
            binary_m += '1'
        else:
            binary_m += '0'
    ```

3.  `binary_m == ''` 이라면 `N` 자체가 이미 모든 비트가 `1` 인 수(`2^L - 1`)이므로 카드 **1장**(`N`)만 고르는 것이 최적이다.

4.  그렇지 않으면 `N` 과 비트 보수 `m = int(binary_m, 2)` 두 장을 골라 XOR하면 정확히 `2^L - 1` 이 된다.  
    `x ⊕ y = 2^L - 1` 일 때 `x` 를 최소화하려면 `y` 가 최대인 `N` 이어야 하므로 `[m, N]` 이 사전 순으로도 가장 앞선다. `sorted` 로 오름차순 정렬해 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())

binary_n = bin(n)[2:]
binary_m = ''

for i in binary_n:
    if binary_m == '' and i == '1':
        pass

    elif i == '0':
        binary_m += '1'

    else:
        binary_m += '0'

if binary_m == '':
    print(1)
    print(int(binary_n, 2))
else:
    print(2)
    for i in sorted([int(binary_n, 2), int(binary_m, 2)]):
        print(i)
```

<br>

### 💾 느낀점

최대 XOR 값이 N의 비트 길이를 모두 1로 채운 수라는 점과, 카드가 최대 2장만 있으면 항상 그 값을 만들 수 있다는 관찰이 핵심이었다.
N의 비트를 뒤집은 보수가 자연스럽게 N보다 작아 사전 순 최소 조건까지 한 번에 만족되는 점이 깔끔했다.
