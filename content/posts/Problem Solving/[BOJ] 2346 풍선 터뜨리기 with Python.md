---
author: ["Jxun-h"]
title: "[BOJ] 2346 풍선 터뜨리기 with Python"
date: "2026-12-15 21:51:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "덱", "자료 구조", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2346" target="_blank">BOJ 2346 풍선 터뜨리기</a>

<br>

### 💡 조건

1.  풍선 N개가 **원형**으로 놓여 있고, 각 풍선에는 이동할 칸 수가 적혀 있다.

2.  1번 풍선부터 터뜨리고, 적힌 수만큼 **이동해 다음 풍선**을 터뜨린다.
    양수면 오른쪽, 음수면 왼쪽이고 **이미 터진 풍선은 건너뛴다.**

3.  터뜨린 순서를 출력한다.

4.  **덱, 자료구조 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
3 2 1 -3 -1
```

#### 실행결과 1

```py
1 4 5 3 2 
```

<br>

### ⌨️ 문제 풀이

1.  제출한 코드는 터진 풍선에 **표시를 남기고**, 이동할 때 표시된 칸을 건너뛴다.

    ```py
    while data[now - 1] == int(1e5):
        now -= 1
        if now == 0:
            now = n
    ```

2.  원형이므로 인덱스가 범위를 벗어나면 반대쪽으로 돌린다.

3.  이 방식은 터진 풍선이 많아지면 건너뛰는 횟수가 늘어난다.

4.  **덱**을 쓰면 더 간단하다. (번호, 값) 쌍을 넣어 두고,
    양수면 왼쪽에서 빼 오른쪽에 붙이기를 반복, 음수면 반대로 하면 된다.
    터진 풍선은 아예 덱에서 빠지므로 건너뛸 필요가 없다.

5.  회전 횟수를 덱 길이로 나눈 나머지만 돌리면 더 줄일 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
data = list(map(int, stdin.readline().split()))
now = 1
move = data[now - 1]
data[now - 1] = int(1e5)
print(now, end=' ')


while 1:
    if data.count(int(1e5)) == n:
        break

    if move < 0:
        temp = move * -1
        for _ in range(temp, 0, -1):
            now -= 1
            if now == 0:
                now = n

            while data[now - 1] == int(1e5):
                now -= 1
                if now == 0:
                    now = n

        print(now, end=' ')
        move = data[now - 1]
        data[now - 1] = int(1e5)

    elif move > 0:
        temp = move
        for _ in range(temp, 0, -1):
            now += 1
            if now > n:
                now = 1

            while data[now - 1] == int(1e5):
                now += 1
                if now > n:
                    now = 1

        print(now, end=' ')
        move = data[now - 1]
        data[now - 1] = int(1e5)
```

<br>

### 💾 느낀점

표시를 남기고 건너뛰는 방식도 동작은 하지만, 터진 풍선을 계속 지나치게 되는 구조였다.
덱으로 바꾸면 "터진 것은 목록에서 사라진다"가 자연히 처리된다는 점이 이 문제의 배울 거리였다.
