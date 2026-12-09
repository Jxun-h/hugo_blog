---
author: ["Jxun-h"]
title: "[BOJ] 10808 알파벳 개수 with Python"
date: "2026-12-09 10:28:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10808" target="_blank">BOJ 10808 알파벳 개수</a>

<br>

### 💡 조건

1.  알파벳 소문자로만 이루어진 단어 S가 주어진다.

2.  **각 알파벳이 몇 개** 들어 있는지 a부터 z까지 순서대로 출력한다.

3.  공백으로 구분해 출력하고, 단어의 길이는 100을 넘지 않는다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
baekjoon
```

#### 실행결과 1

```py
1 1 0 0 1 0 0 0 0 1 1 0 0 1 2 0 0 0 0 0 0 0 0 0 0 0
```

<br>

### ⌨️ 문제 풀이

1.  a부터 z까지 **모두 출력해야** 하므로, 나오지 않은 글자도 0으로 자리를 잡아 둬야 한다.

2.  그래서 26개 열쇠를 미리 0으로 채운 사전을 만든다.
    `chr(x + 97)` 이 `a` 부터 `z` 까지를 만들어 준다.

    ```py
    d = {chr(x + 97): 0 for x in range(26)}
    ```

3.  단어의 글자를 하나씩 보며 해당 열쇠의 값을 1씩 올린다.

    ```py
    for i in stdin.readline().rstrip():
        d[i] += 1
    ```

4.  파이썬 사전은 **넣은 순서를 지키므로**, a부터 z 순으로 만든 사전은 값도 그 순서로 나온다.

5.  그래서 정렬할 필요 없이 값들을 그대로 펼쳐 출력하면 된다.

    ```py
    print(*d.values())
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

d = {chr(x + 97): 0 for x in range(26)}

for i in stdin.readline().rstrip():
    d[i] += 1

print(*d.values())
```

<br>

### 💾 느낀점

개수를 세는 것 자체보다 "나오지 않은 글자도 0으로 출력해야 한다"는 조건이 자료구조를 정했다.
미리 26칸을 만들어 두면 세는 쪽은 조건문 없이 1씩 올리기만 하면 된다.
