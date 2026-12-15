---
author: ["Jxun-h"]
title: "[BOJ] 5354 J박스 with Python"
date: "2026-12-15 18:28:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5354" target="_blank">BOJ 5354 J박스</a>

<br>

### 💡 조건

1.  크기 n이 주어지면 **테두리가 `#`, 안쪽이 `J` 인 n × n 박스**를 출력한다.

2.  박스와 박스 사이에는 **빈 줄을 하나** 출력한다.

3.  박스의 크기는 10 이하다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
3
5
4
```

#### 실행결과 1

```py
###
#J#
###

#####
#JJJ#
#JJJ#
#JJJ#
#####

####
#JJ#
#JJ#
####
```

<br>

### ⌨️ 문제 풀이

1.  줄 번호에 따라 두 가지만 구분하면 된다.
    **첫 줄과 마지막 줄**은 `#` 으로 가득 차고, 그 사이 줄은 `#` + `J` + `#` 이다.

    ```py
    if 1 <= x < n_box-1:
        string = '#'
        for y in range(j_box):
            string += 'J'
        string += '#'
    ```

2.  안쪽 `J` 의 개수는 **n - 2** 개다. 테두리 두 칸을 뺀 값이다.

3.  n이 1이나 2면 안쪽이 없어 모든 줄이 `#` 으로만 채워진다.
    조건식이 그 경우를 자연히 걸러 준다.

4.  박스를 다 찍은 뒤 `print()` 로 빈 줄을 하나 넣었다.

5.  문자열 곱하기(`'J' * (n-2)`)를 쓰면 안쪽 반복문을 없앨 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

t = int(stdin.readline().rstrip())

for step in range(t):
    n_box = int(stdin.readline().rstrip())
    j_box = n_box - 2

    for x in range(n_box):
        string = ''
        if 1 <= x < n_box-1:
            string = '#'
            for y in range(j_box):
                string += 'J'
            string += '#'
            print(string)

        else:
            for x in range(n_box):
                string += '#'
            print(string)
    print()
```

<br>

### 💾 느낀점

테두리와 안쪽을 나누는 조건 하나로 끝나는 문제라, 크기가 작을 때를 따로 처리하지 않아도 됐다.
박스 사이의 빈 줄처럼 출력 형식에 붙은 조건을 놓치면 통째로 틀리니 예제를 먼저 봤다.
