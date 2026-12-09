---
author: ["Jxun-h"]
title: "[BOJ] 5586 JOI와 IOI with Python"
date: "2026-12-09 10:15:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5586" target="_blank">BOJ 5586 JOI와 IOI</a>

<br>

### 💡 조건

1.  문자열에서 **연속한 세 글자가 `JOI` 또는 `IOI`** 인 곳이 각각 몇 군데인지 센다.

2.  첫째 줄에 `JOI` 의 개수, 둘째 줄에 `IOI` 의 개수를 출력한다.

3.  문자열은 대문자로만 이루어져 있고 길이는 10000 이하다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
JOIJOI
```

#### 실행결과 1

```py
2
0
```

#### 예제 2

```py
JOIOIOIOI
```

#### 실행결과 2

```py
1
3
```

#### 예제 3

```py
JOIOIJOINXNXJIOIOIOJ
```

#### 실행결과 3

```py
2
3
```

<br>

### ⌨️ 문제 풀이

1.  길이가 10000 이하라 **모든 시작 위치를 한 번씩 확인해도** 충분하다.

2.  시작 위치 `idx` 에서 세 글자를 잘라 비교한다.
    슬라이싱으로 자르면 비교가 한 줄로 끝난다.

    ```py
    if s[idx: idx + 3] == 'JOI':
        answer[0] += 1
    elif s[idx: idx + 3] == 'IOI':
        answer[1] += 1
    ```

3.  두 패턴은 첫 글자가 달라 같은 자리에서 동시에 맞을 수 없으므로 `elif` 로 둬도 된다.

4.  반복 조건은 `len(s) - 3 >= idx` 다.
    마지막으로 확인할 시작 위치가 길이-3 이기 때문에 그 자리까지 포함된다.

5.  결과는 리스트 하나에 담아 두었다가 줄바꿈을 구분자로 한 번에 출력한다.

    ```py
    print(*answer, sep='\n')
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = stdin.readline().rstrip()
answer = [0, 0]
idx = 0

while len(s) - 3 >= idx:
    if s[idx: idx + 3] == 'JOI':
        answer[0] += 1

    elif s[idx: idx + 3] == 'IOI':
        answer[1] += 1

    idx += 1

print(*answer, sep='\n')
```

<br>

### 💾 느낀점

겹치는 경우를 따로 신경 쓸 필요가 없어서 시작 위치를 한 칸씩 옮기는 가장 단순한 방법이 그대로 답이 됐다.
두 개수를 리스트에 담아 두니 출력도 한 줄로 끝났다.
