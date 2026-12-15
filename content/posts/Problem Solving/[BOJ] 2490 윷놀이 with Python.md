---
author: ["Jxun-h"]
title: "[BOJ] 2490 윷놀이 with Python"
date: "2026-12-15 17:45:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2490" target="_blank">BOJ 2490 윷놀이</a>

<br>

### 💡 조건

1.  윷짝 네 개의 배(0)와 등(1) 정보가 세 줄에 걸쳐 주어진다.

2.  배 1개는 **도(A)**, 배 2개는 **개(B)**, 배 3개는 **걸(C)**,
    배 4개는 **윷(D)**, 등 4개는 **모(E)** 다.

3.  세 줄 각각의 결과를 한 줄에 하나씩 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
0 1 0 1
1 1 1 0
0 0 1 1
```

#### 실행결과 1

```py
B
A
B
```

<br>

### ⌨️ 문제 풀이

1.  결정하는 기준은 **배(0)의 개수** 하나다.

2.  `Counter` 로 센 뒤 키 기준으로 정렬하면 0이 앞에 오므로,
    첫 항목의 개수가 곧 배의 개수가 된다.

    ```py
    chk = sorted(cc(arr).items(), key=lambda x: x[0])[0][1]
    ```

3.  배가 1~3개면 개수를 그대로 A·B·C에 대응시킬 수 있어 **딕셔너리로** 바꿨다.

4.  네 개가 모두 같으면 키가 한 종류뿐이라 위 식의 결과가 4가 된다.
    이때는 `arr[0]` 을 보고 배 네 개면 D, 등 네 개면 E로 갈랐다.

5.  입력이 세 줄 고정이라 `range(3)` 으로 돌렸다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import Counter as cc

result_dict = {
    1: 'A',
    2: 'B',
    3: 'C',
}

for step in range(3):
    arr = list(map(int, stdin.readline().rstrip().split()))

    chk = sorted(cc(arr).items(), key=lambda x: x[0])[0][1]

    if 0 < chk < 4:
        print(result_dict[chk])
    else:
        if arr[0] == 1:
            print('E')
        else:
            print('D')
```

<br>

### 💾 느낀점

배의 개수만 세면 끝나는 문제인데, 네 개가 모두 같을 때 키가 하나만 남는 점이 함정이었다.
개수와 결과가 1:1로 대응하는 부분은 조건문보다 딕셔너리가 읽기 좋았다.
