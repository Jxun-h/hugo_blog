---
author: ["Jxun-h"]
title: "[BOJ] 1931 회의실 배정 with Python"
date: "2026-12-08 10:32:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1931" target="_blank">BOJ 1931 회의실 배정</a>

<br>

### 💡 조건

1.  한 개의 회의실을 사용하려는 **N개의 회의**가 있다.

2.  각 회의에 시작시간과 끝나는 시간이 주어져 있고, **겹치지 않게 하면서 사용할 수 있는 회의의 최대 개수**를 찾는다.

3.  회의는 한번 시작하면 중단될 수 없으며 **한 회의가 끝나는 것과 동시에 다음 회의가 시작될 수 있다.**

4.  **회의의 시작시간과 끝나는 시간이 같을 수도 있다.**

5.  첫째 줄에 회의의 수 N(1 ≤ N ≤ 100,000)이 주어지고, 둘째 줄부터 각 회의의 시작·종료 시간이 주어진다.

6.  시간은 2³¹-1보다 작거나 같은 자연수 또는 0이다.

7.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
11
1 4
3 5
0 6
5 7
3 8
5 9
6 10
8 11
8 12
2 13
12 14
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  **끝나는 시간이 이른 회의부터** 고르는 것이 최적이다. 빨리 끝나야 뒤에 더 많이 넣을 수 있다.

2.  그래서 **종료 시간 기준으로 정렬**한다.

    ```py
    arr.sort(key=lambda x:x[1])
    ```

3.  **종료 시간이 같은 회의들끼리는 시작 시간이 빠른 것을 앞에** 두어야 한다.  
    시작과 끝이 같은 회의(`3 3` 같은 것)가 있을 수 있기 때문이다.

4.  코드에서는 종료 시간이 같은 구간을 찾아 그 구간만 다시 정렬한다.

    ```py
    arr[idx:idx+chk_same+1] = sorted(arr[idx:idx+chk_same+1])
    idx += chk_same+1
    ```

5.  사실 처음부터 `key=lambda x: (x[1], x[0])` 로 정렬하면 이 과정이 통째로 사라진다.

6.  정렬이 끝나면 **마지막으로 고른 회의의 종료 시간 이후에 시작하는 회의**를 차례로 고른다.

    ```py
    if start <= arr[y][0]:
        cnt += 1
        start = arr[y][1]
    ```

7.  "끝나는 것과 동시에 시작 가능"이므로 비교가 `<` 가 아니라 `<=` 다.

8.  첫 회의는 무조건 고르므로 마지막에 1을 더해 출력한다.

9.  N이 10만이라 정렬 한 번과 한 바퀴면 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ipt = stdin.readline
n = int(ipt().rstrip())

arr = []

for x in range(n):
    arr.append(list(map(int, ipt().split())))

arr.sort(key=lambda x:x[1])
idx = 0

while True:
    start = arr[idx][1]

    chk_same = 0
    for x in range(idx+1, n):
        if start == arr[x][1]:
            chk_same += 1
        else:
            break

    arr[idx:idx+chk_same+1] = sorted(arr[idx:idx+chk_same+1])
    idx += chk_same+1
    if idx == n:
        break

start = arr[0][1]

cnt = 0
for y in range(1, n):
    if start <= arr[y][0]:
        cnt += 1
        start = arr[y][1]

print(cnt+1)
```

<br>

### 💾 느낀점

1.  **"빨리 끝나는 회의부터"** 는 그리디의 교과서 같은 예였다.  
    시작 시간 기준으로 정렬하면 바로 반례가 나온다.

2.  **시작과 끝이 같은 회의**가 함정이었다. 종료 시간만으로 정렬하면 그런 회의가 뒤로 밀려 하나를 놓친다.

3.  같은 종료 시간 구간만 따로 다시 정렬하는 코드를 썼는데, 튜플 키 한 줄이면 됐다.  
    돌아가긴 하지만 불필요하게 길어진 부분이다.

4.  `<=` 인지 `<` 인지가 답을 바꾼다. 문제에 "동시에 시작할 수 있다"가 적혀 있으면 등호를 넣어야 한다.
