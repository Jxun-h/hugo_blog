---
author: ["Jxun-h"]
title: "[BOJ] 1259 팰린드롬수 with Python"
date: "2026-12-09 09:22:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1259" target="_blank">BOJ 1259 팰린드롬수</a>

<br>

### 💡 조건

1.  어떤 수의 숫자들을 **뒤에서부터 읽어도 같으면** 팰린드롬수다.

2.  각 줄에 1 이상 99999 이하의 정수가 주어지고, 팰린드롬수면 `yes`, 아니면 `no` 를 출력한다.

3.  입력의 마지막 줄에 **0**이 주어지며 그 줄은 처리하지 않는다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
121
1231
12421
0
```

#### 실행결과 1

```py
yes
no
yes
```

<br>

### ⌨️ 문제 풀이

1.  수로 다루지 않고 **문자열 그대로** 보면 된다. 자리수를 뽑아낼 필요가 없다.

2.  앞 절반을 뒤집어 뒤 절반과 비교한다. 길이가 홀수면 **가운데 글자는 건너뛴다.**

    ```py
    if l % 2 == 0:
        if n[:l // 2][::-1] == n[l//2:]:
    else:
        if n[:l // 2][::-1] == n[l // 2 + 1:]:
    ```

3.  테스트 케이스의 개수가 주어지지 않고 **0이 나오면 끝나는** 형식이라
    `while 1` 로 돌면서 `0` 을 만나면 `break` 한다.

4.  사실 `n == n[::-1]` 한 줄이면 홀짝을 나눌 필요도 없다.
    가운데 글자는 자기 자신과 비교되므로 항상 같기 때문이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    n = stdin.readline().rstrip()
    if n == '0':
        break
    l = len(n)
    if l % 2 == 0:
        if n[:l // 2][::-1] == n[l//2:]:
            print('yes')
        else:
            print('no')

    else:
        if n[:l // 2][::-1] == n[l // 2 + 1:]:
            print('yes')
        else:
            print('no')
```

<br>

### 💾 느낀점

팰린드롬 판정은 통째로 뒤집어 비교하는 것이 가장 짧은데, 절반씩 비교하면서 홀짝을 나눠 보니
왜 통째로 비교해도 되는지가 오히려 분명해졌다.
