---
author: ["Jxun-h"]
title: "[BOJ] 1157 단어 공부 with Python"
date: "2026-12-09 09:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1157" target="_blank">BOJ 1157 단어 공부</a>

<br>

### 💡 조건

1.  알파벳 대소문자로 된 단어에서 **가장 많이 쓰인 알파벳**을 **대문자로** 출력한다.

2.  **대문자와 소문자를 구분하지 않는다.**

3.  가장 많이 쓰인 알파벳이 **여러 개면 `?`** 를 출력한다.

4.  단어의 길이는 1,000,000을 넘지 않는다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
Mississipi
```

#### 실행결과 1

```py
?
```

#### 예제 2

```py
zZa
```

#### 실행결과 2

```py
Z
```

#### 예제 3

```py
z
```

#### 실행결과 3

```py
Z
```

#### 예제 4

```py
baaa
```

#### 실행결과 4

```py
A
```

<br>

### ⌨️ 문제 풀이

1.  대소문자를 구분하지 않으므로 먼저 `lower()` 로 통일한다.

2.  알파벳은 26자뿐이라 **26칸 배열**에 세면 된다.
    `ord(i) - 97` 로 `a` 를 0번 칸에 맞춘다.

    ```py
    a = [0 for _ in range(26)]
    for i in stdin.readline().rstrip().lower():
        a[ord(i) - 97] += 1
    ```

3.  최댓값을 구한 뒤 **그 값이 몇 번 나오는지** 센다.
    두 번 이상이면 최다 알파벳이 여러 개라는 뜻이므로 `?` 다.

    ```py
    res = max(a)
    if a.count(res) > 1:
        print('?')
    ```

4.  하나뿐이면 `index` 로 위치를 찾아 다시 문자로 바꾸고 대문자로 출력한다.

5.  100만 자 입력도 0.1초 안쪽이다. 세는 일이 전부라 길이에 비례한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a = [0 for _ in range(26)]
for i in stdin.readline().rstrip().lower():
    a[ord(i) - 97] += 1

res = max(a)
if a.count(res) > 1:
    print('?')
else:
    print(chr(a.index(res) + 97).upper())
```

<br>

### 💾 느낀점

"여러 개면 `?`" 조건을 어떻게 확인할지가 포인트였는데, **최댓값의 개수를 세는 것**으로 간단히 끝났다.
알파벳을 배열 인덱스로 바꾸는 `ord(c) - 97` 은 문자열 문제에서 계속 쓰게 된다.
