---
author: ["Jxun-h"]
title: "[BOJ] 1254 팰린드롬 만들기 with Python"
date: "2026-12-09 09:20:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1254" target="_blank">BOJ 1254 팰린드롬 만들기</a>

<br>

### 💡 조건

1.  문자열 S의 **뒤에 0개 이상의 문자를 추가**해 팰린드롬을 만든다.

2.  만들 수 있는 **가장 짧은 팰린드롬의 길이**를 출력한다.

3.  S는 소문자로만 이루어져 있고 길이는 최대 50이다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
abab
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
abacaba
```

#### 실행결과 2

```py
7
```

#### 예제 3

```py
qwerty
```

#### 실행결과 3

```py
11
```

#### 예제 4

```py
abdfhdyrbdbsdfghjkllkjhgfds
```

#### 실행결과 4

```py
38
```

<br>

### ⌨️ 문제 풀이

1.  뒤에만 붙일 수 있으므로 **앞부분은 손댈 수 없다.**
    결국 어느 지점부터 뒤쪽이 이미 팰린드롬이면, 그 앞부분을 뒤집어 붙이는 것으로 끝난다.

2.  코드는 붙일 길이를 하나씩 늘려 가며 **직접 만들어 보고** 팰린드롬인지 확인한다.

    ```py
    for i in range(1, len(s) + 1):
        temp = s + ''.join(reversed(s[:-i]))
    ```

3.  팰린드롬 확인은 길이의 홀짝을 나눠서 한다.
    홀수면 가운데 글자를 빼고 앞뒤를 비교해야 한다.

    ```py
    if length % 2 == 0:
        if temp[:mid] == ''.join(reversed(temp[mid:])):
    else:
        if temp[:mid] == ''.join(reversed(temp[mid + 1:])):
    ```

4.  가장 짧은 것을 `ans` 에 남긴다. 초깃값은 최악인 `len(s) * 2` 로 두었다.

5.  더 짧게는 **`s[i:]` 가 팰린드롬이 되는 가장 작은 i** 를 찾아 `len(s) + i` 를 출력해도 같다.
    길이가 50 이하라 어느 쪽이든 충분하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = stdin.readline().rstrip()
data = s + ''.join(reversed(s[:-1]))
ans = len(s) * 2

for i in range(1, len(s) + 1):
    temp = s + ''.join(reversed(s[:-i]))
    length = len(temp)
    mid = length // 2

    if length % 2 == 0:
        if temp[:mid] == ''.join(reversed(temp[mid:])):
            ans = min(ans, length)

    else:
        if temp[:mid] == ''.join(reversed(temp[mid + 1:])):
            ans = min(ans, length)

print(ans)
```

<br>

### 💾 느낀점

"뒤에만 붙일 수 있다"는 제약이 곧 "접미사가 팰린드롬인 지점을 찾아라"로 바뀌는 문제였다.
직접 만들어 확인하는 방식은 느리지만 조건을 그대로 옮겨서 틀릴 여지가 적었다.
