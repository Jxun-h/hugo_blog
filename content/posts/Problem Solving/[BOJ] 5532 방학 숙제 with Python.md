---
author: ["Jxun-h"]
title: "[BOJ] 5532 방학 숙제 with Python"
date: "2026-12-15 20:48:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5532" target="_blank">BOJ 5532 방학 숙제</a>

<br>

### 💡 조건

1.  방학은 **L일**이고, 국어 **A페이지**, 수학 **B페이지**를 풀어야 한다.

2.  하루에 국어는 최대 **C페이지**, 수학은 최대 **D페이지** 풀 수 있다.

3.  숙제를 하지 않고 **놀 수 있는 최대 날의 수**를 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
20
25
30
6
8
```

#### 실행결과 1

```py
15
```

#### 예제 2

```py
15
32
48
4
6
```

#### 실행결과 2

```py
7
```

<br>

### ⌨️ 문제 풀이

1.  국어를 끝내는 데 필요한 날은 `A / C` 의 **올림**, 수학은 `B / D` 의 올림이다.

    ```py
    if a % c == 0:
        arr.append(a // c)
    else:
        arr.append(a // c + 1)
    ```

2.  두 과목은 **같은 날 함께** 할 수 있으므로, 숙제에 드는 날은 **둘 중 더 큰 쪽**이다.

3.  놀 수 있는 날은 전체에서 그만큼 뺀 값이다.

    ```py
    print((l - max(arr)))
    ```

4.  두 날짜를 더하면 안 된다. 하루에 두 과목을 같이 풀 수 있기 때문이다.

5.  숙제를 끝낼 수 있는 입력만 주어지므로 결과가 음수가 되는 경우는 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

l = int(stdin.readline().rstrip())
a = int(stdin.readline().rstrip())
b = int(stdin.readline().rstrip())
c = int(stdin.readline().rstrip())
d = int(stdin.readline().rstrip())

arr = []

if a % c == 0:
    arr.append(a // c)
else:
    arr.append(a // c + 1)

if b % d == 0:
    arr.append(b // d)
else:
    arr.append(b // d + 1)

print((l - max(arr)))
```

<br>

### 💾 느낀점

두 과목을 같은 날 할 수 있다는 점을 놓치면 날짜를 더해 버려 틀린다.
올림 나눗셈 두 번과 최댓값 하나로 끝나는, 조건을 정확히 읽는 것이 전부인 문제였다.
