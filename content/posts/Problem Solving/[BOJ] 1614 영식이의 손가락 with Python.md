---
author: ["Jxun-h"]
title: "[BOJ] 1614 영식이의 손가락 with Python"
date: "2026-12-10 09:35:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1614" target="_blank">BOJ 1614 영식이의 손가락</a>

<br>

### 💡 조건

1.  왼손 엄지(1)부터 새끼(5)까지 차례로 세고, 새끼까지 가면 **다시 거꾸로** 엄지 쪽으로 센다.

2.  다친 손가락의 번호와, 그 손가락으로 **셀 수 있는 횟수**가 주어진다. (횟수는 0 이상 10억 이하)

3.  손가락을 건너뛸 수 없을 때 **셀 수 있는 최대 숫자**를 출력한다.

4.  시작도 할 수 없으면 0을 출력한다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3
```

#### 실행결과 1

```py
15
```

#### 예제 2

```py
1
0
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
5
0
```

#### 실행결과 3

```py
4
```

#### 예제 4

```py
2
48
```

#### 실행결과 4

```py
193
```

<br>

### ⌨️ 문제 풀이

1.  세는 순서는 엄지→새끼→엄지가 한 바퀴이고, **한 바퀴는 8번**이다.
    그래서 다친 손가락이 몇 번째로 다시 돌아오는지를 따지면 식으로 접을 수 있다.

2.  **엄지(1번)와 새끼(5번)** 는 한 바퀴에 한 번만 지나므로 간격이 일정하다.
    엄지는 8번마다, 새끼도 8번마다 돌아온다.

    ```py
    if hurt_finger == 1:
        answer = 8 * heart
    ```

3.  **중지(3번)** 는 한 바퀴에 두 번 지나는데 간격이 4로 일정해서 역시 한 줄로 끝난다.

4.  **검지(2번)와 약지(4번)** 는 한 바퀴에 두 번 지나지만 **간격이 번갈아 다르다.**
    검지는 6과 2, 약지는 2와 6으로 엇갈린다.

    ```py
    elif hurt_finger == 2:
        a, b = 6, 2
    ```

5.  그래서 셀 수 있는 횟수를 반으로 나눠 **긴 간격과 짧은 간격을 번갈아** 더했다.
    횟수가 홀수면 긴 쪽을 한 번 더 쓴다.

    ```py
    temp = heart // 2 + 1
    answer += (hurt_finger - 1) + temp * a + (heart - temp) * b
    ```

6.  앞에 더하는 `hurt_finger - 1` 은 **처음 그 손가락에 닿기 전까지 센 수**다.

7.  횟수가 0이면 그 손가락을 한 번도 쓸 수 없어 앞의 몇 개만 세고 멈춘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

hurt_finger = int(stdin.readline())
heart = int(stdin.readline())
answer = 0
flag = 1

if hurt_finger == 1:
    answer = 8 * heart
    print(answer)
    flag = 0

elif hurt_finger == 2:
    a, b = 6, 2

elif hurt_finger == 3:
    answer += 2 + heart * 4
    print(answer)
    flag = 0

elif hurt_finger == 4:
    a, b = 2, 6

elif hurt_finger == 5:
    answer += 4
    answer += heart * 8
    print(answer)
    flag = 0


if flag:
    if heart % 2 != 0:
        temp = heart // 2 + 1
        answer += (hurt_finger - 1) + temp * a + (heart - temp) * b

    else:
        temp = heart // 2
        answer += (hurt_finger - 1) + temp * a + temp * b

    print(answer)
```

<br>

### 💾 느낀점

손가락마다 돌아오는 간격이 달라서, 경우를 나누고 나서야 식이 보이는 문제였다.
특히 검지와 약지의 간격이 번갈아 바뀐다는 점이 핵심이었고, 거기서 한참 헤맸다.
