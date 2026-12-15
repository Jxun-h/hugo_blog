---
author: ["Jxun-h"]
title: "[BOJ] 10972 다음 순열 with Python"
date: "2026-12-15 19:05:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "순열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10972" target="_blank">BOJ 10972 다음 순열</a>

<br>

### 💡 조건

1.  1부터 N까지의 수로 이루어진 순열이 주어진다.

2.  **사전순으로 바로 다음에 오는 순열**을 출력한다.

3.  마지막 순열(내림차순)이면 **-1** 을 출력한다.

4.  **수학, 순열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
1 2 3 4
```

#### 실행결과 1

```py
1 2 4 3
```

#### 예제 2

```py
5
5 4 3 2 1
```

#### 실행결과 2

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  다음 순열을 만드는 절차는 정해져 있다.

2.  **뒤에서부터** `arr[i-1] < arr[i]` 인 자리를 찾는다.
    이 자리가 바꿀 기준점이고, 찾지 못하면 이미 마지막 순열이라 -1이다.

    ```py
    for i in range(n-1, -1, -1):
        if i == 0:
            print(-1)
            break
        if arr[i - 1] < arr[i]:
    ```

3.  기준점 뒤쪽에서 **기준점보다 큰 수 중 가장 뒤에 있는 것**을 찾아 자리를 바꾼다.

    ```py
    for j in range(n - 1, fi, -1):
        if arr[j] > arr[fi]:
            arr[j], arr[fi] = arr[fi], arr[j]
    ```

4.  마지막으로 기준점 뒤쪽을 **오름차순으로 정렬**하면 바로 다음 순열이 된다.
    뒤쪽은 원래 내림차순이므로 뒤집기만 해도 된다.

5.  기준점을 뒤에서부터 찾는 이유는 **가능한 한 뒤쪽만 바꿔야** 사전순으로 바로 다음이 되기 때문이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = list(map(int, stdin.readline().split()))


for i in range(n-1, -1, -1):
    if i == 0:
        print(-1)
        break

    if arr[i - 1] < arr[i]:
        fi, si = i-1, i

        for j in range(n - 1, fi, -1):
            if arr[j] > arr[fi]:
                temp = arr[j]
                arr[j], arr[fi] = arr[fi], temp

                temp1 = arr[:si]
                temp2 = arr[si:]
                temp2.sort()
                temp1 += temp2
                print(*temp1)
                exit()
```

<br>

### 💾 느낀점

절차가 정해져 있는 문제라 외워 두면 그대로 쓸 수 있지만, 각 단계가 왜 필요한지는 따로 생각해 봐야 했다.
특히 마지막에 뒤쪽을 정렬하는 이유가 "그 뒤로는 가장 작은 배열이어야 한다"는 것임을 알고 나서 납득이 갔다.
