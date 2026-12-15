---
author: ["Jxun-h"]
title: "[BOJ] 1350 진짜 공간 with Python"
date: "2026-12-15 19:21:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1350" target="_blank">BOJ 1350 진짜 공간</a>

<br>

### 💡 조건

1.  디스크는 **클러스터** 단위로 나뉘어 있고, 한 클러스터는 한 파일만 쓸 수 있다.

2.  파일 크기와 클러스터 크기가 주어질 때 **사용한 디스크 공간**을 출력한다.

3.  파일 크기는 10억 이하의 음이 아닌 정수다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
600
512
```

#### 실행결과 1

```py
1024
```

#### 예제 2

```py
5
16 32 128 128 0
32768
```

#### 실행결과 2

```py
131072
```

#### 예제 3

```py
3
4096 33792 76800
1024
```

#### 실행결과 3

```py
114688
```

#### 예제 4

```py
6
0 0 0 0 0 0
8
```

#### 실행결과 4

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  파일마다 필요한 클러스터 수를 구해 **클러스터 크기를 곱해** 더한다.

2.  클러스터보다 작아도 한 개는 써야 하므로 **올림**이다.

    ```py
    temp = data // cluster
    if data - temp * cluster > 0:
        res += ((temp + 1) * cluster)
    else:
        res += (temp * cluster)
    ```

3.  **크기가 0인 파일은 공간을 쓰지 않는다.**
    조건에서 `data != 0` 을 확인해 0을 건너뛴다. 예제에도 이 경우가 있다.

4.  파일이 50개까지, 크기가 10억까지라 합이 커지지만 파이썬에서는 그대로 다룰 수 있다.

5.  올림 나눗셈을 `-(-data // cluster)` 로 쓰면 분기가 사라진다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


n = int(stdin.readline())
arr = list(map(int, stdin.readline().split()))
cluster = int(stdin.readline())
res = 0

for data in arr:
    if data <= cluster and data != 0:
        res += cluster
    elif data > cluster:
        temp = data // cluster
        if data - temp * cluster > 0:
            res += ((temp + 1) * cluster)
        else:
            res += (temp * cluster)

print(res)
```

<br>

### 💾 느낀점

올림 나눗셈에 더해 "크기 0인 파일"이라는 예외가 하나 붙은 문제였다.
예제에 그 경우가 들어 있어서 다행이었고, 없었다면 놓쳤을 것 같다.
