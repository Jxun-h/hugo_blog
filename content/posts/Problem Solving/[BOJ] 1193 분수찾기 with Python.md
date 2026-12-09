---
author: ["Jxun-h"]
title: "[BOJ] 1193 분수찾기 with Python"
date: "2026-12-09 17:15:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1193" target="_blank">BOJ 1193 분수찾기</a>

<br>

### 💡 조건

1.  무한히 큰 배열에 분수들이 대각선 순서로 지그재그로 적혀 있다.

2.  1/1 → 1/2 → 2/1 → 3/1 → 2/2 → 1/3 → ... 순서로 번호가 매겨진다.

3.  X가 주어졌을 때 **X번째 분수**를 구한다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
```

#### 실행결과 1

```py
1/1
```

#### 예제 2

```py
2
```

#### 실행결과 2

```py
1/2
```

#### 예제 3

```py
3
```

#### 실행결과 3

```py
2/1
```

#### 예제 4

```py
4
```

#### 실행결과 4

```py
3/1
```

<br>

### ⌨️ 문제 풀이

1.  분수는 **분자와 분모의 합이 같은 것끼리 한 대각선**을 이루고, 그 대각선의 길이는 1, 2, 3, ... 으로 늘어난다.

2.  그래서 먼저 1부터 더해 가며 **X가 속한 대각선 번호**를 찾는다.

    ```py
    while True:
        if result >= num:
            break
        else:
            room_number += 1
            result += room_number
    ```

3.  그 대각선 **앞까지의 개수**를 `del_cnt` 로 구하면, 대각선 안에서 X가 몇 번째인지(`arr_num`)가 나온다.

4.  대각선은 방향이 번갈아 바뀐다. **짝수 번째 대각선은 분자가 커지는 쪽**, 홀수 번째는 분모가 커지는 쪽이다.

    ```py
    if room_number % 2 == 0:
        print(str(1 + arr_num) + '/' + str(room_number - arr_num))
    else:
        print(str(room_number - arr_num) + '/' + str(1 + arr_num))
    ```

5.  대각선 안에서 분자와 분모의 합은 `대각선 번호 + 1` 로 고정이라, 한쪽만 정하면 나머지가 따라온다.

6.  대각선을 찾는 반복이 X의 제곱근 정도에서 끝나므로 입력이 커져도 부담이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ipt = stdin.readline

num = int(ipt().rstrip())
room_number = 0
result = 0
del_cnt = 0

while True:
    if result >= num:
        break
    else:
        room_number += 1
        result += room_number

for x in range(1, room_number):
    del_cnt += x

arr_num = num - del_cnt - 1

if room_number % 2 == 0:
    # 짝수
    print(str(1 + arr_num) + '/' + str(room_number - arr_num))
else:
    # 홀수
    print(str(room_number - arr_num) + '/' + str(1 + arr_num))
```

<br>

### 💾 느낀점

규칙을 찾는 문제인데, 대각선 단위로 묶어 보는 순간 거의 끝났다.
방향이 번갈아 바뀌는 부분만 예제로 확인하면 되는 문제였고, 분자와 분모의 합이 고정이라는 점이 식을 짧게 만들어 줬다.
