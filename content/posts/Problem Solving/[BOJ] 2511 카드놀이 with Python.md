---
author: ["Jxun-h"]
title: "[BOJ] 2511 카드놀이 with Python"
date: "2026-12-15 17:45:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2511" target="_blank">BOJ 2511 카드놀이</a>

<br>

### 💡 조건

1.  A와 B가 카드를 한 장씩 뒤집어 **10라운드**를 진행한다.

2.  숫자가 큰 쪽이 승점 3점, 비기면 양쪽 모두 1점이다.

3.  두 사람의 총 승점을 출력하고, 다음 줄에 승자를 출력한다.
    총 승점이 같으면 **마지막에 이긴 사람**이 승자이고, 모두 비겼으면 D를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 5 6 7 0 1 2 3 9 8
1 2 3 4 5 6 7 8 9 0
```

#### 실행결과 1

```py
16 13
A
```

#### 예제 2

```py
9 1 7 2 6 3 0 4 8 5
6 3 9 2 1 0 7 4 8 5
```

#### 실행결과 2

```py
13 13
B
```

#### 예제 3

```py
7 1 6 2 3 0 5 9 4 8
7 1 6 2 3 0 5 9 4 8
```

#### 실행결과 3

```py
10 10
D
```

<br>

### ⌨️ 문제 풀이

1.  두 리스트를 `zip` 으로 묶어 라운드마다 비교했다.

2.  이긴 쪽에 3점, 비기면 양쪽에 1점을 준다.
    이때 **이긴 사람을 `winner` 에 덮어쓰면** 반복이 끝난 뒤 마지막에 이긴 사람이 남는다.

    ```py
    for x, y in zip(a, b):
        if x < y:
            w_b += 3
            winner = 'B'
    ```

3.  총점이 다르면 점수가 높은 쪽이 승자다.

4.  총점이 같은 경우는 두 가지다.
    한 번이라도 이긴 적이 있으면 `winner` 에 값이 남아 있으므로 그 사람이 승자이고,
    값이 비어 있으면 모든 라운드를 비긴 것이므로 D를 출력한다.

5.  마지막 승자를 따로 저장하지 않으면 동점 처리를 할 수 없어, 이 변수가 핵심이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a = list(map(int, stdin.readline().rstrip().split()))
b = list(map(int, stdin.readline().rstrip().split()))
w_a, w_b = 0, 0
winner = ''

for x, y in zip(a, b):
    if x < y:
        w_b += 3
        winner = 'B'

    elif x > y:
        w_a += 3
        winner = 'A'

    else:
        w_a += 1
        w_b += 1

print(w_a, w_b)

if w_a > w_b:
    print('A')

elif w_a < w_b:
    print('B')

elif winner != '' and w_a == w_b:
    print(winner)

else:
    print('D')
```

<br>

### 💾 느낀점

동점일 때의 규칙 때문에 점수만으로는 부족하고 마지막에 이긴 사람을 들고 있어야 했다.
덮어쓰기만으로 마지막 값이 남는다는 점을 이용하니 따로 인덱스를 추적할 필요가 없었다.
