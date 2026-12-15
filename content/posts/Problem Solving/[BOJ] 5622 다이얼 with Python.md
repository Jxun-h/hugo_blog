---
author: ["Jxun-h"]
title: "[BOJ] 5622 다이얼 with Python"
date: "2026-12-15 18:40:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5622" target="_blank">BOJ 5622 다이얼</a>

<br>

### 💡 조건

1.  다이얼 전화기에서 숫자 **1을 거는 데 2초**가 걸리고, 한 칸 옆으로 갈 때마다 1초씩 더 걸린다.

2.  알파벳은 다이얼의 숫자에 묶여 있다. (ABC는 2, DEF는 3, ..., WXYZ는 9)

3.  단어가 주어질 때 **전화를 거는 데 필요한 최소 시간**을 출력한다.

4.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
WA
```

#### 실행결과 1

```py
13
```

#### 예제 2

```py
UNUCIC
```

#### 실행결과 2

```py
36
```

<br>

### ⌨️ 문제 풀이

1.  글자마다 어느 숫자에 묶여 있는지 찾고, 그 숫자를 거는 데 걸리는 시간을 더하면 된다.

2.  숫자 n을 거는 시간은 **n + 1초**다. 1이 2초이므로 그렇게 된다.

3.  글자 묶음을 리스트로 적어 두면 **인덱스가 곧 숫자 - 2** 가 된다.
    그래서 걸리는 시간은 `인덱스 + 3` 이다.

    ```py
    dial = ['ABC', 'DEF', 'GHI', 'JKL', 'MNO', 'PQRS', 'TUV', 'WXYZ']
    if a[j] in i:
        ret += dial.index(i)+3
    ```

4.  글자가 묶음 안에 있는지는 `in` 으로 확인했다. 문자열에 바로 쓸 수 있어 편하다.

5.  글자와 시간을 딕셔너리로 미리 만들어 두면 찾는 과정 없이 바로 더할 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
ipt = stdin.readline

dial = ['ABC', 'DEF', 'GHI', 'JKL', 'MNO', 'PQRS', 'TUV', 'WXYZ']
a = ipt().rstrip()
ret = 0
for j in range(len(a)):
    for i in dial:
        if a[j] in i:
            ret += dial.index(i)+3
print(ret)
```

<br>

### 💾 느낀점

글자 묶음을 리스트로 두고 인덱스를 쓰는 방식이, 표를 그대로 코드로 옮긴 느낌이라 마음에 들었다.
숫자 하나당 걸리는 시간이 n+1이라는 것만 찾으면 나머지는 더하기였다.
