---
author: ["Jxun-h"]
title: "[BOJ] 1371 가장 많은 글자 with Python"
date: "2026-12-09 09:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1371" target="_blank">BOJ 1371 가장 많은 글자</a>

<br>

### 💡 조건

1.  글이 주어지면 **가장 많이 나온 글자**를 출력한다.

2.  여러 개일 경우에는 **알파벳 순으로 앞서는 것부터 모두 공백 없이** 출력한다.

3.  글은 최대 50줄이고 각 줄은 최대 50글자이며, 공백과 소문자만 있다.
    알파벳은 적어도 하나 이상 있다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
english is a west germanic
language originating in england
and is the first language for
most people in the united
kingdom the united states
canada australia new zealand
ireland and the anglophone
caribbean it is used
extensively as a second
language and as an official
language throughout the world
especially in common wealth
countries and in many
international organizations
```

#### 실행결과 1

```py
a
```

#### 예제 2

```py
baekjoon online judge
```

#### 실행결과 2

```py
eno
```

#### 예제 3

```py
abc a
```

#### 실행결과 3

```py
a
```

#### 예제 4

```py
abc
ab
```

#### 실행결과 4

```py
ab
```

<br>

### ⌨️ 문제 풀이

1.  a부터 z까지를 키로 하는 사전을 만들어 두고, 줄마다 `count` 로 더한다.

    ```py
    dictionary = {chr(x): 0 for x in range(97, 123)}

    for _ in range(50):
        s = stdin.readline().rstrip()
        for i in range(97, 123):
            dictionary[chr(i)] += s.count(chr(i))
    ```

2.  글이 최대 50줄이므로 50번 읽는다.
    줄이 그보다 적으면 `readline()` 이 빈 문자열을 주므로 그대로 두어도 된다.

3.  개수가 많은 순으로 정렬하고 앞에서부터 찍되, **직전보다 작아지는 순간 멈춘다.**

    ```py
    for key, val in sorted(dictionary.items(), key=lambda x: -x[1]):
        if val >= max_val:
            print(key, end='')
            max_val = val
        else:
            break
    ```

4.  동점이 여럿이면 알파벳 순이어야 하는데, 사전을 **a부터 순서대로** 만들었고
    파이썬 정렬이 **안정 정렬**이라 같은 개수끼리는 그 순서가 그대로 유지된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

dictionary = {chr(x): 0 for x in range(97, 123)}

for _ in range(50):
    s = stdin.readline().rstrip()
    for i in range(97, 123):
        dictionary[chr(i)] += s.count(chr(i))


max_val = 0
for key, val in sorted(dictionary.items(), key=lambda x: -x[1]):
    if val >= max_val:
        print(key, end='')
        max_val = val
    else:
        break
```

<br>

### 💾 느낀점

동점 처리를 따로 하지 않았는데도 알파벳 순이 나오는 이유가 **안정 정렬** 때문이라는 걸 짚고 넘어갔다.
우연히 맞는 것과 성질 때문에 맞는 것은 다르니 확인해 둘 필요가 있었다.
