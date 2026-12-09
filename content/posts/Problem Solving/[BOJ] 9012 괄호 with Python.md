---
author: ["Jxun-h"]
title: "[BOJ] 9012 괄호 with Python"
date: "2026-12-09 10:23:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "스택", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9012" target="_blank">BOJ 9012 괄호</a>

<br>

### 💡 조건

1.  `(` 와 `)` 로만 이루어진 문자열이 **올바른 괄호 문자열**인지 판단한다.

2.  `(())()` 와 `((()))` 는 올바르지만 `(()(`, `(())()))`, `(()` 는 아니다.

3.  올바르면 `YES`, 아니면 `NO` 를 출력한다.

4.  문자열의 길이는 2 이상 50 이하다.

5.  **문자열, 스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6
(())())
(((()())()
(()())((()))
((()()(()))(((())))()
()()()()(()()())()
(()((())()(
```

#### 실행결과 1

```py
NO
NO
YES
NO
YES
NO
```

#### 예제 2

```py
3
((
))
())(()
```

#### 실행결과 2

```py
NO
NO
NO
```

<br>

### ⌨️ 문제 풀이

1.  괄호가 한 종류뿐이라 **스택을 쌓을 필요도 없다.**
    열린 괄호의 개수만 세면 된다.

2.  `(` 를 만나면 1 늘리고 `)` 를 만나면 1 줄인다.

    ```py
    if i == '(':
        cnt += 1
    else:
        cnt -= 1
    ```

3.  중간에 **음수가 되면** 짝이 없는 닫는 괄호가 나온 것이므로 그 자리에서 `False` 다.

    ```py
    if cnt < 0:
        return False
    ```

4.  끝까지 돌고 나서 `cnt` 가 0이어야 모든 괄호가 짝을 이룬 것이다.
    0이 아니면 닫히지 않은 괄호가 남아 있다.

5.  이 두 조건(중간에 음수가 되지 않고, 끝에 0)이 올바른 괄호 문자열의 정의와 같다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def check(str):
    cnt = 0
    for i in str:
        if i == '(':
            cnt += 1
        else:
            cnt -= 1
            if cnt < 0:
                return False

    if cnt == 0:
        return True
    else:
        return False


for _ in range(int(stdin.readline())):
    if check(list(stdin.readline().rstrip())):
        print('YES')
    else:
        print('NO')
```

<br>

### 💾 느낀점

괄호 종류가 하나뿐이면 스택에 넣고 빼는 대신 개수만 세도 된다는 점이 이 문제의 핵심이었다.
"중간에 음수가 되면 안 된다"는 조건이 빠지면 `)(` 같은 경우를 놓치게 되는데, 두 조건을 짝으로 기억해 두면 좋을 것 같다.
