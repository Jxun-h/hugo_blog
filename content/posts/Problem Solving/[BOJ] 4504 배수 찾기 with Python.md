---
author: ["Jxun-h"]
title: "[BOJ] 4504 배수 찾기 with Python"
date: "2026-12-15 20:36:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4504" target="_blank">BOJ 4504 배수 찾기</a>

<br>

### 💡 조건

1.  정수 **n**과 수의 목록이 주어진다.

2.  목록의 각 수가 **n의 배수인지** 판정해 정해진 문장으로 출력한다.

3.  0이 나오면 입력이 끝난다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1
7
99
321
777
0
```

#### 실행결과 1

```py
1 is NOT a multiple of 3.
7 is NOT a multiple of 3.
99 is a multiple of 3.
321 is a multiple of 3.
777 is a multiple of 3.
```

<br>

### ⌨️ 문제 풀이

1.  나머지가 0이면 배수다.

    ```py
    if k % n == 0:
        print('{} is a multiple of {}.'.format(k, n))
    ```

2.  아니면 `NOT` 이 들어간 문장을 출력한다. **대문자와 마침표까지** 형식 그대로 맞춰야 한다.

3.  첫 줄의 n은 한 번만 읽고, 그다음부터 목록을 읽는다.

4.  0을 만나면 멈추고 출력하지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
while 1:
    k = int(stdin.readline().rstrip())

    if k == 0:
        break
    else:
        if k % n == 0:
            print('{} is a multiple of {}.'.format(k, n))
        else:
            print('{} is NOT a multiple of {}.'.format(k, n))
```

<br>

### 💾 느낀점

나머지 판정 한 줄에 출력 문장만 맞추면 되는 문제였다.
영어 문장이 두 가지로 갈려서 오타를 내지 않도록 복사해 쓰는 편이 안전했다.
