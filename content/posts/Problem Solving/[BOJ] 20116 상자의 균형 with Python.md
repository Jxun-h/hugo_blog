---
author: ["Jxun-h"]
title: "[BOJ] 20116 상자의 균형 with Python"
date: "2026-12-15 23:38:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20116" target="_blank">BOJ 20116 상자의 균형</a>

<br>

### 💡 조건

1.  **2L × 2L** 크기의 상자들을 바닥부터 차곡차곡 쌓는다.

2.  i번 상자의 중심 x좌표가 주어질 때, 탑이 **무너지지 않는지** 판정한다.

3.  안정적이면 `stable`, 아니면 `unstable` 을 출력한다.

4.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 10
0 10 9
```

#### 실행결과 1

```py
stable
```

#### 예제 2

```py
4 10
1 9 11 13
```

#### 실행결과 2

```py
unstable
```

#### 예제 3

```py
2 1
0 -3
```

#### 실행결과 3

```py
unstable
```

<br>

### ⌨️ 문제 풀이

1.  어떤 상자가 버티려면, **그 위에 쌓인 상자들의 무게중심**이 그 상자의 폭 안에 있어야 한다.

2.  위쪽부터 내려오면서 **누적 무게중심**을 계산한다.
    상자들의 질량이 같으므로 **x좌표의 평균**이 무게중심이다.

    ```py
    temp += arr[i]
    if not(arr[i-1] - L < temp / (n - i) < arr[i-1] + L):
        print('unstable')
    ```

3.  아래 상자의 중심에서 **±L 안에** 들어와야 한다. 상자의 반폭이 L이기 때문이다.

4.  하나라도 벗어나면 무너지므로 바로 끝낸다.

5.  위에서부터 내려오며 누적하면 각 단계의 평균을 다시 계산하지 않아도 된다.

6.  경계에 정확히 걸치는 경우는 **포함하지 않는다.** 부등호를 등호 없이 썼다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, L = map(int, stdin.readline().split())
arr = list(map(int, stdin.readline().split()))

temp = 0
tf = True

for i in range(n - 1, 0, -1):
    temp += arr[i]
    if not(arr[i-1] - L < temp / (n - i) < arr[i-1] + L):
        print('unstable')
        exit()

print('stable')
```

<br>

### 💾 느낀점

물리 문제처럼 보이지만 결국 "위쪽 평균이 아래 폭 안에 드는가"를 확인하는 일이었다.
위에서부터 누적하는 방향을 잡으면 계산이 한 번 훑는 것으로 끝난다.
