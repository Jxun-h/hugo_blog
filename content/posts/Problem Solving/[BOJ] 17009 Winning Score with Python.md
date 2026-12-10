---
author: ["Jxun-h"]
title: "[BOJ] 17009 Winning Score with Python"
date: "2026-12-10 09:52:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17009" target="_blank">BOJ 17009 Winning Score</a>

<br>

### 💡 조건

1.  두 팀(Apples, Bananas)의 **3점슛·2점슛·자유투 성공 횟수**가 한 줄에 하나씩, 팀마다 세 줄씩 주어진다.

2.  각 값은 0 이상 100 이하의 정수다.

3.  점수가 높은 팀을 출력한다. Apples면 `A`, Bananas면 `B`, 같으면 `T` 다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
3
7
8
9
6
```

#### 실행결과 1

```py
B
```

#### 예제 2

```py
7
3
0
6
4
1
```

#### 실행결과 2

```py
T
```

<br>

### ⌨️ 문제 풀이

1.  읽는 순서가 **3점·2점·1점**으로 정해져 있으므로, 그 점수를 곱해 더하면 된다.

    ```py
    for s in [3,2,1]:
        if team == 0:
            apple += int(stdin.readline()) * s
    ```

2.  두 팀의 입력 형식이 같으므로 바깥 반복으로 팀을 바꿔 가며 같은 코드를 썼다.

3.  점수를 모두 더한 뒤 크기를 비교해 세 가지 중 하나를 출력한다.

4.  두 반복을 따로 쓰는 것보다 줄이 줄지만, 팀을 번호로 구분하는 조건이 안쪽에 하나 들어간다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
apple = 0
banana = 0

for team in range(2):
    for s in [3,2,1]:
        if team == 0:
            apple += int(stdin.readline()) * s
        else:
            banana += int(stdin.readline()) * s

if apple > banana:
    print('A')
elif apple < banana:
    print('B')
else:
    print('T')
```

<br>

### 💾 느낀점

입력 순서가 곧 배점이라 반복문 하나로 묶을 수 있었던 문제였다.
같은 형식이 두 번 반복될 때 바깥 반복으로 감싸는 방식은 다른 문제에서도 자주 쓰게 된다.
