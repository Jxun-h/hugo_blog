---
author: ["Jxun-h"]
title: "[BOJ] 11720 숫자의 합 with Python"
date: "2026-12-09 10:35:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11720" target="_blank">BOJ 11720 숫자의 합</a>

<br>

### 💡 조건

1.  N개의 숫자가 **공백 없이** 한 줄에 쓰여 있다.

2.  이 숫자를 **모두 더해** 출력한다.

3.  N은 1 이상 100 이하다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
1
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
5
54321
```

#### 실행결과 2

```py
15
```

#### 예제 3

```py
25
7000000000000000000000000
```

#### 실행결과 3

```py
7
```

#### 예제 4

```py
11
10987654321
```

#### 실행결과 4

```py
46
```

<br>

### ⌨️ 문제 풀이

1.  공백이 없으므로 `split()` 으로는 나눌 수 없다.
    대신 문자열을 **`list` 로 만들면 글자 하나씩** 떨어진다.

    ```py
    list(stdin.readline().rstrip())
    ```

2.  떨어진 글자를 `map(int, ...)` 로 한꺼번에 정수로 바꾼다.

3.  그걸 `sum` 에 넘기면 합이 나온다.

    ```py
    print(sum(map(int, list(stdin.readline().rstrip()))))
    ```

4.  첫 줄의 N은 쓰지 않지만 **읽기는 해야** 둘째 줄이 제자리에서 읽힌다.
    그래서 값을 받지 않고 `int(stdin.readline())` 만 적어 두었다.

5.  숫자의 개수가 100 이하라 길이에 대한 걱정은 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

int(stdin.readline())
print(sum(map(int, list(stdin.readline().rstrip()))))
```

<br>

### 💾 느낀점

숫자가 붙어 있는 입력은 `list` 로 감싸는 것만으로 자릿수 분리가 된다는 점이 핵심이었다.
쓰지 않는 N을 읽기만 하고 버리는 줄이, 입력 위치를 맞추기 위해 꼭 필요하다는 것도 같이 보였다.
