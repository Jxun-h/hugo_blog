---
author: ["Jxun-h"]
title: "[BOJ] 10973 이전 순열 with Python"
date: "2026-12-09 16:50:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10973" target="_blank">BOJ 10973 이전 순열</a>

<br>

### 💡 조건

1.  1부터 N까지의 수로 이루어진 순열이 주어진다. (1 ≤ N ≤ 10,000)

2.  **사전순으로 바로 이전에 오는 순열**을 출력한다.

3.  주어진 순열이 사전순으로 가장 처음(오름차순)이면 **-1** 을 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
1 2 3 4
```

#### 실행결과 1

```py
-1
```

#### 예제 2

```py
5
5 4 3 2 1
```

#### 실행결과 2

```py
5 4 3 1 2
```

<br>

### ⌨️ 문제 풀이

1.  이전 순열은 **뒤에서부터 내림차순이 깨지는 자리**를 찾는 데서 시작한다.
    여기서는 `arr[i] > arr[i + 1]` 인 가장 **마지막** 위치를 `k` 로 잡았다.

    ```py
    for i in range(n - 1):
        if arr[i] > arr[i + 1]:
            k = i
    ```

2.  그런 자리가 하나도 없으면 전체가 오름차순이라는 뜻이므로 **-1** 을 출력하고 끝낸다.

3.  다음으로 `k` 보다 뒤에서 **`arr[k]` 보다 작은 값 중 가장 뒤에 있는 것**을 `p` 로 잡아 둘을 맞바꾼다.
    바꾸고 나면 `k` 자리의 값이 한 칸 작아진다.

4.  마지막으로 `k` 뒤쪽을 **내림차순으로 정렬**해 그 범위에서 가장 큰 순열로 만든다.
    앞자리를 줄였으니 뒤는 최대가 되어야 바로 이전 순열이 된다.

    ```py
    temp = arr[k + 1:]
    temp.sort(reverse=True)
    ans = arr[:k + 1] + temp
    ```

5.  `k` 를 찾는 반복과 `p` 를 찾는 반복이 모두 끝까지 도는 형태라 둘 다 선형으로 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = list(map(int, stdin.readline().split()))
k, p = -1, -1

for i in range(n - 1):
    if arr[i] > arr[i + 1]:
        k = i

if k == -1:
    print(-1)
    exit()

for i in range(k + 1, n):
    if arr[i] < arr[k]:
        p = i

arr[k], arr[p] = arr[p], arr[k]
temp = arr[k + 1:]
temp.sort(reverse=True)
ans = arr[:k + 1] + temp
print(*ans)
```

<br>

### 💾 느낀점

다음 순열과 부호만 뒤집으면 되는 문제인데, 바꿀 값을 고르는 조건에서 한 번 더 생각하게 됐다.
뒤쪽을 내림차순으로 정렬하는 마지막 단계가 왜 필요한지 예제를 손으로 적어 보고서야 납득이 됐다.
