---
author: ["Jxun-h"]
title: "[BOJ] 6378 디지털 루트 with Python"
date: "2026-12-09 10:19:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6378" target="_blank">BOJ 6378 디지털 루트</a>

<br>

### 💡 조건

1.  양의 정수 N의 **모든 자리수를 더한다.**

2.  더한 값이 한 자리면 그 수가 **디지털 루트**이고,
    두 자리 이상이면 한 자리가 될 때까지 다시 더한다.

3.  한 줄에 하나씩 수가 주어지고, 입력의 마지막 줄은 `0` 이다.

4.  수는 최대 **1000자리**다.

5.  **문자열, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
24
39
0
```

#### 실행결과 1

```py
6
3
```

<br>

### ⌨️ 문제 풀이

1.  1000자리라 정수로 받아도 파이썬은 문제없지만, **자리수를 더해야** 하므로 문자열로 다룬다.

2.  각 자리를 떼어 리스트로 만든 다음, `+` 로 이어 붙이면 그대로 덧셈 수식이 된다.
    그걸 `eval` 에 넘겨 한 번에 더한다.

    ```py
    arr = list(n)
    eval('+'.join(arr))
    ```

3.  결과가 한 자리가 될 때까지 같은 과정을 반복한다.
    한 자리인지는 **길이가 1인지**로 확인한다.

    ```py
    if len(str(eval('+'.join(arr)))) == 1:
        result = eval('+'.join(arr))
        break
    ```

4.  아직 두 자리 이상이면 그 결과를 다시 자리별로 쪼개 `arr` 에 넣고 돌아간다.

5.  1000자리를 다 더해도 9000 정도라 두세 번이면 한 자리가 된다.

6.  입력의 끝은 줄이 `0` 하나일 때로 판단하고 반복을 끝낸다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    n = stdin.readline().rstrip()

    if len(n) == 1 and int(n[0]) == 0:
        break

    arr = list(n)

    while 1:
        if len(str(eval('+'.join(arr)))) == 1:
            result = eval('+'.join(arr))
            break

        else:
            arr = list(str(eval('+'.join(arr))))

    print(result)
```

<br>

### 💾 느낀점

자리수를 쪼개고 더하는 과정이 "문자열을 `+` 로 잇고 계산한다"는 한 줄로 표현돼서 재미있었다.
9로 나눈 나머지를 쓰는 공식도 있지만, 문제에 적힌 과정을 그대로 따라가는 쪽이 설명과 코드가 일치해서 좋았다.
