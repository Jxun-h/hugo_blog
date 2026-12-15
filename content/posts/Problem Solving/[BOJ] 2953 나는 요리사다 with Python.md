---
author: ["Jxun-h"]
title: "[BOJ] 2953 나는 요리사다 with Python"
date: "2026-12-15 18:05:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2953" target="_blank">BOJ 2953 나는 요리사다</a>

<br>

### 💡 조건

1.  참가자 다섯 명이 각각 **네 개의 평가 점수**를 받는다.

2.  각 참가자의 점수는 받은 네 점수의 합이다.

3.  **우승자의 번호와 그 점수**를 출력한다.

4.  우승자가 유일한 경우만 입력으로 주어진다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 4 4 5
5 4 4 4
5 5 4 4
5 5 5 4
4 4 4 5
```

#### 실행결과 1

```py
4 19
```

#### 예제 2

```py
4 4 3 3
5 4 3 5
5 5 2 4
5 5 5 1
4 4 4 4
```

#### 실행결과 2

```py
2 17
```

<br>

### ⌨️ 문제 풀이

1.  줄을 읽을 때 바로 더해 **참가자별 합계만** 리스트에 담았다.

    ```py
    arr.append(sum(list(map(int, stdin.readline().rstrip().split()))))
    ```

2.  최고점은 `max`, 그 사람의 번호는 `index` 로 찾는다.

3.  참가자 번호는 1부터이므로 인덱스에 1을 더한다.

    ```py
    print(arr.index(m)+1, m)
    ```

4.  우승자가 유일하다는 조건이 있어 동점 처리를 하지 않아도 된다.

5.  점수를 전부 저장할 필요 없이 합만 들고 있으면 되는 문제다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
for x in range(5):
    arr.append(sum(list(map(int, stdin.readline().rstrip().split()))))
m = max(arr)
print(arr.index(m)+1, m)
```

<br>

### 💾 느낀점

줄 단위로 들어오는 값을 그 자리에서 합쳐 두면 뒤에 할 일이 `max` 와 `index` 뿐이었다.
번호가 1부터 시작하는 문제에서 인덱스에 1을 더하는 것은 이제 거의 반사적으로 하게 된다.
