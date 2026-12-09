---
author: ["Jxun-h"]
title: "[BOJ] 3613 Java vs C++ with Python"
date: "2026-12-09 10:15:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3613" target="_blank">BOJ 3613 Java vs C++</a>

<br>

### 💡 조건

1.  Java 형식 변수명은 소문자로 시작하고 **단어의 첫 글자만 대문자**로 쓴다. (`javaIdentifier`)

2.  C++ 형식 변수명은 **소문자만** 쓰고 단어를 **밑줄**로 구분한다. (`c_identifier`)

3.  입력이 Java 형식이면 C++ 형식으로, C++ 형식이면 Java 형식으로 바꿔 출력한다.

4.  둘 다 아니면 `Error!` 를 출력한다.

5.  변수명은 알파벳과 밑줄로만 이루어지고 길이는 100 이하다.

6.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
long_and_mnemonic_identifier
```

#### 실행결과 1

```py
longAndMnemonicIdentifier
```

<br>

### ⌨️ 문제 풀이

1.  두 형식은 **밑줄이 있느냐**로 갈린다.
    밑줄이 하나라도 있으면 C++ 형식이어야 하고, 없으면 Java 형식이어야 한다.

    ```py
    if '_' in s:
        print(to_java(s))
    else:
        print(to_cpp(s))
    ```

2.  `to_java()` 는 C++ 형식을 Java 형식으로 바꾼다.
    먼저 **형식이 깨진 경우**를 걸러 낸다.
    밑줄로 시작하거나 끝나거나 두 개가 붙어 있으면 단어가 비게 되므로 `Error!` 다.

    ```py
    if string[0] == '_' or string[-1] == '_' or '__' in string:
        return 'Error!'
    ```

3.  C++ 형식에는 대문자가 올 수 없으므로, 돌다가 대문자를 만나면 역시 `Error!` 다.

4.  밑줄을 만나면 표시만 해 두고 건너뛰고, **다음 글자를 대문자로** 바꿔 붙인다.

    ```py
    if i == '_':
        under = True
        continue
    if under:
        under = False
        ret += i.upper()
        continue
    ```

5.  `to_cpp()` 는 반대다.
    Java 형식은 소문자로 시작해야 하므로 첫 글자가 대문자면 `Error!` 다.

6.  이후로는 대문자를 만날 때마다 **밑줄을 앞에 붙이고 소문자로** 바꾼다.

    ```py
    if i.isupper():
        ret += '_' + i.lower()
    ```

7.  밑줄도 대문자도 없는 변수명은 양쪽 형식 모두에 맞는데, 이때는 입력이 그대로 출력된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = stdin.readline().rstrip().replace(' ', '')
ans = ''


def to_java(string):
    if string[0] == '_' or string[-1] == '_' or '__' in string:
        return 'Error!'

    ret = ''
    under = False

    for i in string:
        if i.isupper():
            return 'Error!'

        if i == '_':
            under = True
            continue

        if under:
            under = False
            ret += i.upper()
            continue

        ret += i

    return ret


def to_cpp(string):
    if string[0].isupper():
        return 'Error!'

    ret = ''
    for i in string:
        if i.isupper():
            ret += '_' + i.lower()

        else:
            ret += i

    return ret


if '_' in s:
    print(to_java(s))
else:
    print(to_cpp(s))
```

<br>

### 💾 느낀점

변환 자체보다 **어떤 경우가 오류인지** 빠짐없이 적는 쪽이 어려웠다.
밑줄이 양 끝에 오거나 두 개가 붙는 경우는 "단어가 비어 버린다"는 하나의 이유로 묶여서, 조건을 외우지 않아도 되는 게 다행이었다.
