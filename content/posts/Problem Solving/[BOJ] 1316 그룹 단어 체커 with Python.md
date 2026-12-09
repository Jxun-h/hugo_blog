---
author: ["Jxun-h"]
title: "[BOJ] 1316 그룹 단어 체커 with Python"
date: "2026-12-09 09:26:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1316" target="_blank">BOJ 1316 그룹 단어 체커</a>

<br>

### 💡 조건

1.  **그룹 단어**란 단어에 있는 모든 문자가 **연속해서만** 나타나는 단어다.
    `ccazzzzbb` 는 그룹 단어이고, `aabbbccb` 는 b가 떨어져 나와서 그룹 단어가 아니다.

2.  단어 N개 중 **그룹 단어의 개수**를 출력한다.

3.  N은 100 이하, 단어는 소문자이고 길이는 100 이하이다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
happy
new
year
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
4
aba
abab
abcabc
a
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
5
ab
aa
aca
ba
bb
```

#### 실행결과 3

```py
4
```

#### 예제 4

```py
2
yzyzy
zyzyz
```

#### 실행결과 4

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  먼저 **중복된 글자가 있는지**부터 본다.
    `len(단어) > len(set(단어))` 가 아니면 모든 글자가 한 번씩만 나온 것이라 무조건 그룹 단어다.

2.  중복이 있으면 글자마다 확인한다.
    그 글자가 n번 나온다면, **그 글자를 n개 이어 붙인 덩어리**가 단어 안에 통째로 들어 있어야 한다.

    ```py
    cnt_num_in_str = input_str.count(step)

    if cnt_num_in_str > 1:
        str_group = ''
        for step2 in range(cnt_num_in_str):
            str_group += step

        if str_group not in input_str:
            check = False
            break
    ```

3.  떨어져 나오면 그 덩어리가 통째로 존재할 수 없으므로 바로 걸린다.

4.  더 흔한 방법은 앞 글자와 다를 때만 "이미 본 글자인지" 확인하는 것이다.
    한 번만 훑으면 되지만, 위 방식도 길이가 100 이하라 충분하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
ipt = stdin.readline

step_num = int(ipt().rstrip())
# 개수 체크
cnt = 0

for x in range(step_num):
    check = True
    input_str = ipt().rstrip()

    if len(input_str) > len(set(input_str)):
        for step in set(input_str):
            cnt_num_in_str = input_str.count(step)

            if cnt_num_in_str > 1:
                str_group = ''

                for step2 in range(cnt_num_in_str):
                    str_group += step

                if str_group not in input_str:
                    check = False
                    break
            else:
                continue
        if check:
            cnt += 1
    else:
        cnt+=1

print(cnt)
```

<br>

### 💾 느낀점

"연속해서만 나온다"를 **"같은 글자 덩어리가 통째로 들어 있는가"**로 바꿔 본 풀이였다.
조건을 다른 표현으로 바꿔 보는 연습이 됐다.
