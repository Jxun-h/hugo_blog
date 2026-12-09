---
author: ["Jxun-h"]
title: "[BOJ] 17413 단어 뒤집기 2 with Python"
date: "2026-12-09 10:42:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "스택", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17413" target="_blank">BOJ 17413 단어 뒤집기 2</a>

<br>

### 💡 조건

1.  문자열 S에서 **단어만 뒤집어** 출력한다.

2.  **태그**는 `<` 로 시작해 `>` 로 끝나는 부분 문자열이고 **뒤집지 않는다.**

3.  단어는 소문자와 숫자로 이루어지며, 연속한 두 단어는 공백 하나로 구분한다.

4.  태그와 단어 사이에는 공백이 없고, `<` 와 `>` 는 번갈아 나오며 `<` 가 먼저 온다.

5.  S의 길이는 100,000 이하다.

6.  **문자열, 스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
baekjoon online judge
```

#### 실행결과 1

```py
noojkeab enilno egduj
```

#### 예제 2

```py
<open>tag<close>
```

#### 실행결과 2

```py
<open>gat<close>
```

#### 예제 3

```py
<ab cd>ef gh<ij kl>
```

#### 실행결과 3

```py
<ab cd>fe hg<ij kl>
```

#### 예제 4

```py
one1 two2 three3 4fourr 5five 6six
```

#### 실행결과 4

```py
1eno 2owt 3eerht rruof4 evif5 xis6
```

<br>

### ⌨️ 문제 풀이

1.  앞에서부터 한 글자씩 보면서 **지금이 태그 안인지 밖인지**만 알면 된다.
    그 상태를 `f` 에 둔다.

2.  `<` 를 만나면 태그가 시작된 것이다.
    이때 **모아 두던 단어가 있으면 먼저 뒤집어 내보낸다.**
    태그와 단어 사이에는 공백이 없으므로 이 처리가 없으면 단어가 태그에 붙어 버린다.

    ```py
    if k == '<':
        f = 1
        if temp != '':
            answer += temp[::-1]
            temp = ''
    ```

3.  태그 안(`f == 1`)에서는 글자를 그대로 붙인다.
    `>` 를 만나면 상태를 되돌린다.

4.  태그 밖에서는 글자를 `temp` 에 모았다가, **공백을 만나는 순간** 뒤집어 내보낸다.

    ```py
    if k == ' ':
        answer += temp[::-1] + ' '
        temp = ''
    ```

5.  마지막 단어는 뒤에 공백이 없어 내보낼 기회가 없다.
    그래서 입력 끝에 **공백을 하나 붙여** 두고 시작한다.

    ```py
    q = deque(list(s + ' '))
    ```

6.  한 글자씩 앞에서 꺼내므로 `deque` 를 쓴다. 문자열을 매번 자르지 않아도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque


def solution(s):
    answer = ''
    q = deque(list(s + ' '))
    f = 0
    temp = ''

    while q:
        k = q.popleft()

        if k == '>':
            f = 0
            answer += k
            continue

        if k == '<':
            f = 1
            if temp != '':
                answer += temp[::-1]
                temp = ''

        if f == 1:
            answer += k
            continue

        if k == ' ':
            answer += temp[::-1] + ' '
            temp = ''
            continue

        temp += k
    return answer


print(solution(stdin.readline().rstrip()))
```

<br>

### 💾 느낀점

상태 변수 하나로 태그 안팎을 가르는 구조라, 분기는 많아도 각각이 하는 일은 단순했다.
마지막 단어를 흘리지 않으려고 입력 끝에 공백을 덧붙인 것이, 경계 처리를 코드가 아니라 **입력 쪽에서** 해결한 방법이라 기억에 남았다.
