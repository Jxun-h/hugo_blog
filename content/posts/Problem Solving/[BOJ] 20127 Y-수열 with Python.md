---
author: ["Jxun-h"]
title: "[BOJ] 20127 Y-수열 with Python"
date: "2026-12-15 23:38:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20127" target="_blank">BOJ 20127 Y-수열</a>

<br>

### 💡 조건

1.  수열의 **앞 k개를 맨 뒤로 옮겨** 증가수열 또는 감소수열을 만든다.

2.  가능한 **k**를 출력하고, 불가능하면 -1을 출력한다.

3.  옮기지 않는 경우는 k = 0이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
3 4 5 1 2
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
5
3 5 4 1 2
```

#### 실행결과 2

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  수열을 원형으로 보면, **순서가 꺾이는 지점이 한 곳뿐**이어야 회전해서 정렬할 수 있다.

2.  그래서 앞에서부터 훑으며 **내림차순으로 꺾이는 횟수**를 센다.

    ```py
    if arr[i] > arr[i + 1]:
        idx = i
        cnt += 1
    if cnt > 1:
        return False
    ```

3.  꺾인 곳이 한 군데면 그 **다음 위치가 시작점**, 즉 k가 된다.

4.  꺾인 곳이 없으면 이미 정렬된 수열이라 k = 0이다.

5.  마지막 원소와 첫 원소도 이어 붙여 **원형으로** 확인해야 한다.

6.  감소수열도 같은 방식으로 반대 방향을 한 번 더 확인한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = list(map(int, stdin.readline().split()))


def check_up():
    idx = -1
    cnt = 0
    for i in range(n - 1):
        if arr[i] > arr[i + 1]:
            idx = i
            cnt += 1
        if cnt > 1:
            return False

    if arr[-1] <= arr[0] or cnt == 0:
        return idx
    else:
        return False


def check_down():
    cnt = 0
    idx = -1
    for i in range(n - 1):
        if arr[i] < arr[i + 1]:
            idx = i
            cnt += 1
        if cnt > 1:
            return False

    if arr[-1] >= arr[0] or cnt == 0:
        return idx
    else:
        return False


# up
up_res = check_up()
# down
down_res = check_down()

if n == 1 or len(set(arr)) == 1:
    print(0)
    exit()

if up_res == -1 or down_res == -1:
    print(0)
else:
    if down_res is not False and up_res is not False:
        print(min(down_res + 1, up_res + 1))
    elif down_res is not False and up_res is False:
        print(down_res + 1)
    elif down_res is False and up_res is not False:
        print(up_res + 1)
    else:
        print(-1)
```

<br>

### 💾 느낀점

회전해서 정렬되는 수열은 "꺾이는 곳이 한 군데"라는 성질로 판정된다는 점이 핵심이었다.
원형이라 마지막과 처음을 잇는 비교를 빠뜨리면 조용히 틀리는 자리가 하나 있다.
