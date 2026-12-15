---
author: ["Jxun-h"]
title: "[BOJ] 9437 사라진 페이지 찾기 with Python"
date: "2026-12-15 21:05:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9437" target="_blank">BOJ 9437 사라진 페이지 찾기</a>

<br>

### 💡 조건

1.  시험지는 종이 한 장에 **네 쪽**이 인쇄된다. 전체 쪽수는 **n**이다.

2.  어떤 쪽 **p**가 인쇄된 종이를 버렸을 때, **함께 사라진 나머지 쪽**을 출력한다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
12 2
12 9
8 3
0
```

#### 실행결과 1

```py
1 11 12 
3 4 10 
4 5 6 
```

<br>

### ⌨️ 문제 풀이

1.  종이 한 장에는 **앞뒤로 네 쪽**이 들어간다.
    바깥쪽 장에는 `1, 2, n-1, n` 이, 그다음 장에는 `3, 4, n-3, n-2` 가 들어간다.

2.  제출한 코드는 **앞에서 두 쪽, 뒤에서 두 쪽**을 꺼내 장을 만들어 간다.

    ```py
    pages.append([y_arr.pop(), y_arr.pop(), x_arr.pop(), x_arr.pop()])
    ```

3.  만든 장 중에서 p가 들어 있는 것을 찾고, **p를 뺀 나머지 세 쪽**을 정렬해 출력한다.

4.  식으로 구하려면 p가 몇 번째 장인지 `(p-1) // 2` 로 알아낸 뒤,
    그 장의 네 쪽을 계산하면 된다. 장을 모두 만들지 않아도 된다.

5.  입력 끝까지 반복하므로 예외로 종료를 처리했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    try:
        n, p = map(int, stdin.readline().rstrip().split())
        x_arr = [x for x in range(1, n+1)]
        y_arr = list(reversed(x_arr))

        pages = []

        for step in range(n // 4):
            pages.append([y_arr.pop(), y_arr.pop(), x_arr.pop(), x_arr.pop()])

        for step in pages:
            try:
                t = step.index(p)

                del step[t]
                for q in sorted(step):
                    print(q, end=' ')
                print()
                break
            except:
                continue

    except:
        break
```

<br>

### 💾 느낀점

종이 한 장에 네 쪽이 들어간다는 구조를 그림으로 확인하는 것이 먼저였다.
장을 모두 만들어 찾는 대신 식으로 바로 구할 수 있는데, 눈으로 확인하기에는 만들어 보는 쪽이 편했다.
