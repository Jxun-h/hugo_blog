---
author: ["Jxun-h"]
title: "[BOJ] 1541 잃어버린 괄호 with Python"
date: "2026-12-08 10:26:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1541" target="_blank">BOJ 1541 잃어버린 괄호</a>

<br>

### 💡 조건

1.  세준이는 양수와 **+, -, 그리고 괄호**를 가지고 식을 만들었다. 그리고 **괄호를 모두 지웠다.**

2.  **괄호를 적절히 쳐서 이 식의 값을 최소로** 만든다.

3.  첫째 줄에 식이 주어진다. 식은 `0`~`9`, `+`, `-` 만으로 이루어져 있고 가장 처음과 마지막 문자는 숫자이다.

4.  연속해서 두 개 이상의 연산자가 나타나지 않고, **5자리보다 많이 연속되는 숫자는 없다.**

5.  **수는 0으로 시작할 수 있다.** 입력으로 주어지는 식의 길이는 50보다 작거나 같다.

6.  첫째 줄에 정답을 출력한다.

7.  **그리디 알고리즘, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
55-50+40
```

#### 실행결과 1

```py
-35
```

#### 예제 2

```py
10+20+30+40
```

#### 실행결과 2

```py
100
```

#### 예제 3

```py
00009-00009
```

#### 실행결과 3

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  **`-` 가 처음 나온 뒤로는 전부 빼는 것**이 최소다.  
    `-` 뒤의 `+` 들을 괄호로 묶어 버리면 그 합이 통째로 빠지기 때문이다.

2.  `55-50+40` 은 `55-(50+40)` 으로 묶어 `-35` 가 된다.

3.  그래서 식을 **`-` 기준으로 쪼갠다.**

    ```py
    math_arr = ipt().rstrip().split('-')
    ```

4.  `-` 가 하나도 없으면 전부 더하면 끝이다.

    ```py
    if len(math_arr) == 1:
        math_arr = list(map(int, math_arr[0].split('+')))
        result = sum(math_arr)
    ```

5.  첫 조각은 더하고, **나머지 조각은 전부 뺀다.**

6.  조각이 숫자 하나면 `int()` 로 바로 바꾸고, `+` 가 섞여 있으면 그 합을 빼야 한다.  
    `isalnum()` 으로 둘을 구분한다.

    ```py
    if math_arr[step].isalnum():
        result -= int(math_arr[step])
    ```

7.  `+` 가 섞인 조각은 `eval` 로 계산을 시도한다. `50+40` 이면 90이 나온다.

8.  그런데 **`00009+00008` 처럼 0으로 시작하는 수가 있으면 `eval` 이 터진다.**  
    파이썬 3에서는 `00009` 가 문법 오류이기 때문이다. 그래서 `try` 로 감싸고, 실패하면 직접 쪼개 더한다.

    ```py
    try:
        result -= int(eval(math_arr[step]))
    except:
        result -= sum(list(map(int, math_arr[step].split('+'))))
    ```

9.  사실 처음부터 `split('+')` 로 더하면 `eval` 없이 끝난다. 예외 처리가 그 역할을 대신하고 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ipt = stdin.readline
math_arr = ipt().rstrip().split('-')

if len(math_arr) == 1:
    math_arr = list(map(int, math_arr[0].split('+')))
    result = sum(math_arr)
else:
    if math_arr[0].isalnum():
        result = int(math_arr[0])
    else:
        result = sum(list(map(int, math_arr[0].split('+'))))
    for step in range(1, len(math_arr)):
        if math_arr[step].isalnum():
            result -= int(math_arr[step])
        else:
            try:
                result -= int(eval(math_arr[step]))
            except:
                result -= sum(list(map(int, math_arr[step].split('+'))))

print(result)
```

<br>

### 💾 느낀점

1.  **"첫 `-` 이후로는 전부 뺀다"** 는 한 문장이 이 문제의 전부였다.  
    괄호를 어디에 칠지 고민할 필요가 없다.

2.  `eval` 을 쓴 건 지금 보면 돌아가는 길이었다.  
    `split('+')` 로 더하는 쪽이 짧고 예외도 없다.

3.  **0으로 시작하는 수에서 `eval` 이 터진다**는 걸 예제 3번이 잡아 줬다.  
    파이썬 3가 `00009` 를 문법 오류로 보는 줄 몰랐다.

4.  문제 조건에 "수는 0으로 시작할 수 있다"가 괜히 적혀 있는 게 아니었다.  
    조건에 굳이 적힌 문장은 보통 함정이다.
