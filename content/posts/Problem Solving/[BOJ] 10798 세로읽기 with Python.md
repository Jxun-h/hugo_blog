---
author: ["Jxun-h"]
title: "[BOJ] 10798 세로읽기 with Python"
date: "2026-12-09 10:28:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10798" target="_blank">BOJ 10798 세로읽기</a>

<br>

### 💡 조건

1.  다섯 개의 단어가 한 줄에 하나씩 주어진다.

2.  **같은 자리의 글자를 위에서 아래로** 읽고, 자리를 오른쪽으로 옮겨 가며 계속 읽는다.

3.  그 자리에 글자가 없으면 **읽지 않고 건너뛴다.**

4.  읽은 순서대로 공백 없이 출력한다.

5.  각 줄은 1글자 이상 15글자 이하이고 길이는 서로 다를 수 있다.

6.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
ABCDE
abcde
01234
FGHIJ
fghij
```

#### 실행결과 1

```py
Aa0FfBb1GgCc2HhDd3IiEe4Jj
```

#### 예제 2

```py
AABCDD
afzz
09121
a8EWg6
P5h3kx
```

#### 실행결과 2

```py
Aa0aPAf985Bz1EhCz2W3D1gkD6x
```

<br>

### ⌨️ 문제 풀이

1.  줄마다 길이가 달라서 그대로 세로로 읽으면 **인덱스 범위를 벗어난다.**

2.  그래서 먼저 가장 긴 줄의 길이를 구해 두고, **짧은 줄의 뒤를 공백으로 채워** 길이를 맞춘다.

    ```py
    length = max(length, len(data))
    ...
    words.append(temp[i] + ' ' * (length - len(temp[i])))
    ```

3.  길이가 같아지면 자리 `i` 를 바깥 반복, 줄 `j` 를 안쪽 반복으로 돌리는 것만으로 세로로 읽힌다.

    ```py
    for i in range(length):
        for j in range(5):
            ans += words[j][i]
    ```

4.  채워 넣은 공백은 원래 없던 글자이므로 마지막에 **한꺼번에 지운다.**

    ```py
    ans = ans.replace(' ', '')
    ```

5.  입력에 공백이 들어오지 않는다고 했기 때문에, 이렇게 지워도 원래 글자가 사라질 일이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

temp, words = [], []
length = 0
ans = ''

for i in range(5):
    data = stdin.readline().rstrip()
    length = max(length, len(data))
    temp.append(data)

for i in range(5):
    words.append(temp[i] + ' ' * (length - len(temp[i])))


for i in range(length):
    for j in range(5):
        ans += words[j][i]

ans = ans.replace(' ', '')
print(ans)
```

<br>

### 💾 느낀점

길이가 제각각인 것을 조건문으로 걸러 내는 대신, **길이를 맞춘 뒤 나중에 지우는** 방식으로 돌아간 것이 이 코드의 특징이다.
입력에 공백이 없다는 조건이 있었기에 쓸 수 있는 방법이라, 조건을 먼저 확인하는 게 중요했다.
