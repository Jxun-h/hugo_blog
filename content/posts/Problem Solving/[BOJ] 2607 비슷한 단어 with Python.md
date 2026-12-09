---
author: ["Jxun-h"]
title: "[BOJ] 2607 비슷한 단어 with Python"
date: "2026-12-09 09:50:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2607" target="_blank">BOJ 2607 비슷한 단어</a>

<br>

### 💡 조건

1.  두 단어가 **같은 종류의 문자로, 같은 개수만큼** 이루어져 있으면 「같은 구성」이다.

2.  같은 구성이거나, 한 단어에서 **문자 하나를 더하거나 빼거나 바꿔서** 같은 구성이 되면 「비슷한 단어」다.

3.  첫 번째 단어와 비슷한 단어가 **몇 개인지** 출력한다.

4.  단어는 대문자로만 이루어지고 개수는 100개 이하, 길이는 10 이하다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
DOG
GOD
GOOD
DOLL
```

#### 실행결과 1

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  순서는 상관없고 **구성만** 보면 되므로 각 단어를 글자 단위로 **정렬해** 둔다.

    ```py
    word = [sorted(list(inp[i])) for i in range(n)]
    ```

2.  기준은 **두 단어 중 긴 쪽의 길이**다.
    거기서 공통으로 쓰인 글자 수를 빼면 "몇 글자를 손봐야 하는가"가 나온다.

    ```py
    find = [len(inp[i]) if len(inp[i]) >= len(word[0]) else len(word[0]) for i in range(n)]
    ```

3.  첫 단어의 글자를 하나씩 들고 i번째 단어에서 찾는다.
    찾으면 `find[i]` 를 1 줄이고, **그 자리를 공백으로 바꿔** 같은 글자를 두 번 세지 않게 한다.

    ```py
    if word[i][k] == word[0][j]:
        find[i] -= 1
        word[i][k] = ' '
        break
    ```

4.  남은 값이 0이면 같은 구성, 1이면 한 글자를 더하거나 뺀 것이다.
    그래서 **`find[i] <= 1`** 인 단어를 세면 된다.

5.  길이가 같은데 한 글자만 다른 경우도 긴 쪽 길이에서 공통 글자 수를 뺀 값이 1이 되므로 "바꾸기"까지 같은 식으로 걸린다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
inp = []
word = []
for i in range(n):
    inp.append(stdin.readline().rstrip())

word = [sorted(list(inp[i])) for i in range(n)]
find = [len(inp[i]) if len(inp[i]) >= len(word[0]) else len(word[0]) for i in range(n)]

for i in range(1, n):
    for j in range(len(word[0])):
        for k in range(len(word[i])):
            if word[i][k] == word[0][j]:
                find[i] -= 1
                word[i][k] = ' '
                break

cnt = 0
for i in range(1, n):
    if find[i] <= 1:
        cnt += 1
print(cnt)
```

<br>

### 💾 느낀점

더하기·빼기·바꾸기 세 경우를 따로 나눠야 하나 싶었는데, **긴 쪽 길이 − 공통 글자 수**라는 하나의 값으로 전부 설명된다는 게 재미있었다.
세고 나서 그 자리를 공백으로 덮는 방식이 개수까지 맞춰 주는 점도 깔끔했다.
