---
author: ["Jxun-h"]
title: "[BOJ] 4084 Viva la Diferencia with Python"
date: "2026-12-15 18:18:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4084" target="_blank">BOJ 4084 Viva la Diferencia</a>

<br>

### 💡 조건

1.  네 수 a, b, c, d에 대해 **|a-b|, |b-c|, |c-d|, |d-a|** 를 구해 새로운 네 수로 삼는다.

2.  이 과정을 **네 수가 모두 같아질 때까지** 반복한다.

3.  반복한 **횟수**를 출력한다.

4.  `0 0 0 0` 이 나오면 입력이 끝난다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 3 5 9
4 3 2 1
1 1 1 1
0 0 0 0
```

#### 실행결과 1

```py
6
4
0
```

<br>

### ⌨️ 문제 풀이

1.  설명된 과정을 그대로 반복하면 된다. 멈추는 조건은 **네 수가 모두 같을 때**다.

    ```py
    if a == b == c == d:
        print(cnt)
    ```

2.  네 값을 동시에 바꿔야 하므로 **a를 미리 임시 변수에 저장**해 둔다.
    `d - a` 를 계산할 때 a가 이미 바뀌어 있으면 결과가 달라진다.

    ```py
    tmp = a
    a = abs(a - b)
    ...
    d = abs(d - tmp)
    ```

3.  파이썬이라면 `a, b, c, d = abs(a-b), abs(b-c), abs(c-d), abs(d-a)` 로
    오른쪽을 먼저 다 계산하게 해 임시 변수를 없앨 수도 있다.

4.  처음부터 네 수가 같으면 0을 출력한다. 반복에 들어가기 전에 확인하므로 자연스럽게 처리된다.

5.  횟수를 세는 변수는 테스트 케이스마다 0으로 되돌린다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

cnt = 0
while 1:
    a, b, c, d = map(int, stdin.readline().rstrip().split())

    if a == b == c == d == 0:
        break
    else:
        while 1:
            if a == b == c == d:
                print(cnt)
                cnt = 0
                break
            else:
                tmp = a
                a = abs(a - b)
                b = abs(b - c)
                c = abs(c - d)
                d = abs(d - tmp)
                cnt += 1
```

<br>

### 💾 느낀점

값을 동시에 갱신해야 하는 전형적인 문제로, 임시 변수를 두지 않으면 조용히 틀린다.
파이썬의 다중 대입을 쓰면 이런 실수가 아예 생기지 않는다는 걸 쓰면서 다시 떠올렸다.
