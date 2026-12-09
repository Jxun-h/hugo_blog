---
author: ["Jxun-h"]
title: "[BOJ] 4949 균형잡힌 세상 with Python"
date: "2026-12-09 10:18:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "스택", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4949" target="_blank">BOJ 4949 균형잡힌 세상</a>

<br>

### 💡 조건

1.  문자열에 들어 있는 소괄호 `()` 와 대괄호 `[]` 의 **균형이 맞는지** 판단한다.

2.  왼쪽 괄호는 같은 종류의 오른쪽 괄호와만 짝을 이루고, 짝은 1:1 이어야 한다.

3.  짝을 이루는 두 괄호 **사이의 문자열도 균형**이 잡혀야 한다.

4.  각 문자열은 온점으로 끝나고, **온점 하나만 있는 줄**이 입력의 끝이다.

5.  균형이 맞으면 `yes`, 아니면 `no` 를 출력한다.

6.  **문자열, 스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
So when I die (the [first] I will see in (heaven) is a score list).
[ first in ] ( first out ).
Half Moon tonight (At least it is better than no Moon at all].
A rope may form )( a trail in a maze.
Help( I[m being held prisoner in a fortune cookie factory)].
([ (([( [ ] ) ( ) (( ))] )) ]).
 .
.
```

#### 실행결과 1

```py
yes
yes
no
no
no
yes
yes
```

<br>

### ⌨️ 문제 풀이

1.  알파벳과 공백은 판단에 아무 영향이 없으므로 **괄호만 골라** `chk` 에 모은다.

    ```py
    if i == '(' or i == ')' or i == '[' or i == ']':
        chk += i
    ```

2.  괄호가 하나도 없으면 균형이 맞는 것이므로 바로 `True` 다.

3.  나머지는 스택으로 푼다.
    여는 괄호를 만나면 **짝이 될 닫는 괄호를 미리 넣어 둔다.**
    이렇게 하면 나중에 종류를 비교할 때 변환이 필요 없다.

    ```py
    if i == '(':
        status.append(')')
    ```

4.  닫는 괄호를 만났을 때 확인할 것은 두 가지다.
    스택이 비어 있으면 짝이 될 왼쪽 괄호가 없는 것이고,
    스택 맨 위와 종류가 다르면 엇갈린 것이다. 둘 다 `False` 다.

    ```py
    elif not status and (i == ')' or i == ']'):
        return False
    elif i != status[-1]:
        return False
    ```

5.  맨 위와 같으면 짝이 맞은 것이므로 꺼낸다.

6.  끝까지 돌고 나서 **스택이 비어 있어야** 균형이 맞는다.
    남아 있으면 닫히지 않은 괄호가 있다는 뜻이다.

    ```py
    return True if not status else False
    ```

7.  입력은 줄 수가 정해져 있지 않으므로 온점 하나를 만날 때까지 계속 읽는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def check(s):
    chk = ''
    for i in s:
        if i == '(' or i == ')' or i == '[' or i == ']':
            chk += i

    if chk == '':
        return True

    status, cnt = [], 0
    for i in chk:
        if i == '(':
            status.append(')')
            cnt += 1
        elif i == '[':
            status.append(']')
            cnt += 1

        elif not status and (i == ')' or i == ']'):
            return False

        elif i != status[-1]:
            return False

        elif i == status[-1]:
            status.pop()

    return True if not status else False


while 1:
    string = stdin.readline().rstrip()
    if string == '.':
        break

    if check(string):
        print('yes')
    else:
        print('no')
```

<br>

### 💾 느낀점

"짝이 될 닫는 괄호를 미리 스택에 넣는다"는 방식이 생각보다 편했다.
꺼낼 때 여는 괄호를 닫는 괄호로 바꾸는 과정이 통째로 사라져서, 비교가 글자 하나로 끝났다.
