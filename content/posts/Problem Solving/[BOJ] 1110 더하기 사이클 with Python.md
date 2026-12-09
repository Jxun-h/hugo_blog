---
author: ["Jxun-h"]
title: "[BOJ] 1110 더하기 사이클 with Python"
date: "2026-12-09 17:00:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1110" target="_blank">BOJ 1110 더하기 사이클</a>

<br>

### 💡 조건

1.  0 이상 99 이하의 정수 N이 주어진다.

2.  주어진 수가 10보다 작으면 **앞에 0을 붙여 두 자리**로 만든다.

3.  각 자리의 숫자를 더하고, **원래 수의 오른쪽 자리**와 **합의 오른쪽 자리**를 이어 붙여 새로운 수를 만든다.

4.  이 과정을 반복해 **원래 수로 돌아올 때까지 걸린 횟수**(사이클의 길이)를 출력한다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
26
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
55
```

#### 실행결과 2

```py
3
```

#### 예제 3

```py
1
```

#### 실행결과 3

```py
60
```

#### 예제 4

```py
0
```

#### 실행결과 4

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  수를 **문자열로 다루면** 자리를 떼어 붙이는 일이 그대로 문자열 연산이 된다.

2.  한 자리로 들어오면 앞에 `'0'` 을 붙여 두 자리로 맞춘다. 시작값은 `check_str` 에 따로 보관한다.

    ```py
    if len(num_str) == 1:
        num_str = check_str = '0' + num_str
    ```

3.  새 수의 앞자리는 **지금 수의 오른쪽 자리**, 뒷자리는 **두 자리의 합의 오른쪽 자리**다.
    합이 두 자리면 뒤 한 글자만 남긴다.

    ```py
    second_num = str(int(num_str[0]) + int(num_str[1]))

    if len(second_num) > 1:
        second_num = second_num[1]
    ```

4.  만들어진 수가 처음 수와 같아질 때까지 돌면서 `count` 를 센다.

5.  반복 조건을 `check_str != result_str` 로 두어 **한 번은 반드시 돌게** 했다.
    0처럼 한 번 만에 자기 자신으로 돌아오는 수도 1이 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ipt = stdin.readline

num_str = check_str = ipt().rstrip()

result_str = ''
count = 0

if len(num_str) == 1:
    num_str = check_str = '0' + num_str

while check_str != result_str:
    first_num = num_str[1]
    second_num = str(int(num_str[0]) + int(num_str[1]))

    if len(second_num) > 1:
        second_num = second_num[1]

    result_str = first_num + second_num
    num_str = result_str
    count += 1

print(count)
```

<br>

### 💾 느낀점

숫자를 숫자로만 다루려다 자릿수 처리가 번거로워져 문자열로 바꿔 풀었다.
시작값을 따로 들고 있어야 한다는 점과, 반복을 최소 한 번은 돌려야 한다는 점이 이 문제의 핵심이었던 것 같다.
