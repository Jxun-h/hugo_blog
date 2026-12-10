---
author: ["Jxun-h"]
title: "[BOJ] 1547 공 with Python"
date: "2026-12-10 09:25:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1547" target="_blank">BOJ 1547 공</a>

<br>

### 💡 조건

1.  컵 세 개가 일렬로 엎어져 있고, **1번 컵 아래에 공**이 들어 있다.

2.  컵 두 개를 골라 위치를 맞바꾸는 일을 M번 한다. (M ≤ 50)

3.  공은 움직이지 않으므로 **컵이 바뀌면 공이 든 컵도 따라 바뀐다.**

4.  마지막에 공이 들어 있는 **컵의 번호**를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
3 1
2 3
3 1
3 2
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
2
1 2
3 1
```

#### 실행결과 2

```py
2
```

#### 예제 3

```py
5
2 3
1 3
2 3
2 1
3 1
```

#### 실행결과 3

```py
3
```

#### 예제 4

```py
9
1 2
3 2
1 2
2 1
2 1
3 2
1 3
3 1
1 2
```

#### 실행결과 4

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  컵의 자리마다 **공이 있는지 없는지**만 들고 있으면 된다.

    ```py
    cups = [True, False, False]
    ```

2.  두 자리를 맞바꾸라는 명령이 오면 리스트의 두 칸을 그대로 바꾼다.

    ```py
    tmp = cups[x-1]
    cups[x - 1] = cups[y - 1]
    cups[y - 1] = tmp
    ```

3.  번호는 1부터인데 리스트는 0부터이므로 1을 빼서 쓴다.

4.  X와 Y가 같을 수도 있는데, 같은 칸을 자기 자신과 바꾸는 것이라 값이 그대로 유지된다.

5.  모든 명령이 끝나면 `True` 가 있는 자리를 찾아 1을 더해 출력한다.

6.  공이 컵 바깥으로 나가는 경우는 없다고 했으므로 -1을 출력하는 경우는 생기지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

cups = [True, False, False]

m = int(stdin.readline().rstrip())

for step in range(m):
    x, y = map(int, stdin.readline().split())
    tmp = cups[x-1]
    cups[x - 1] = cups[y - 1]
    cups[y - 1] = tmp

for t in range(len(cups)):
    if cups[t] is True:
        print(t+1)
```

<br>

### 💾 느낀점

공의 위치만 숫자로 들고 다녀도 되지만, 자리마다 참·거짓을 두는 쪽이 맞바꾸는 동작을 그대로 옮길 수 있어 택했다.
같은 컵을 두 번 고르는 입력이 있다는 점만 확인해 두면 되는 문제였다.
