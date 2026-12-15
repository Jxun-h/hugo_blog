---
author: ["Jxun-h"]
title: "[BOJ] 11024 더하기 4 with Python"
date: "2026-12-15 19:11:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11024" target="_blank">BOJ 11024 더하기 4</a>

<br>

### 💡 조건

1.  테스트 케이스마다 수 N개가 한 줄에 주어진다.

2.  각 줄의 **합**을 한 줄에 하나씩 출력한다.

3.  수는 10,000 이하의 자연수다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
1 2 3 4 5
5 4 5 4 2 3 1 2
```

#### 실행결과 1

```py
15
26
```

<br>

### ⌨️ 문제 풀이

1.  개수를 따로 주지 않으므로 **한 줄을 통째로 읽어** 더하면 된다.

    ```py
    print(sum(list(map(int, stdin.readline().rstrip().split()))))
    ```

2.  `split()` 이 공백으로 나눠 주므로 몇 개가 들어오든 상관없다.

3.  테스트 케이스 수만큼 반복한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    print(sum(list(map(int, stdin.readline().rstrip().split()))))
```

<br>

### 💾 느낀점

개수를 알려 주지 않는 입력이라 오히려 코드가 짧아졌다.
`split()` 에 맡기면 개수를 셀 필요가 없다는 점이 이 문제의 전부였다.
