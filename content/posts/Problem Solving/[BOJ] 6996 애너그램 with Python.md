---
author: ["Jxun-h"]
title: "[BOJ] 6996 애너그램 with Python"
date: "2026-12-09 08:58:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6996" target="_blank">BOJ 6996 애너그램</a>

<br>

### 💡 조건

1.  두 단어 A와 B가 주어진다. A의 알파벳 순서를 바꿔 B를 만들 수 있으면 **애너그램**이다.

2.  각 테스트 케이스마다 애너그램인지 아닌지를 정해진 문구로 출력한다.

3.  테스트 케이스는 100개 미만이고 단어 길이는 100 이하, 소문자로만 이루어진다.

4.  **정렬, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
blather reblath
maryland landam
bizarre brazier
```

#### 실행결과 1

```py
blather & reblath are anagrams.
maryland & landam are NOT anagrams.
bizarre & brazier are anagrams.
```

<br>

### ⌨️ 문제 풀이

1.  애너그램인지는 **글자 구성이 같은지**만 보면 된다.
    `sorted(a) == sorted(b)` 한 줄로도 판별된다.

2.  코드는 사전으로 센다. 먼저 B의 글자 개수를 세어 두고,

    ```py
    for i in data[1]:
        if i not in d:
            d[i] = 1
        else:
            d[i] += 1
    ```

3.  A의 글자로 하나씩 차감한다.
    사전에 없는 글자가 나오거나 이미 0이면 애너그램이 아니다.

4.  마지막에 `sum(d.values()) == 0` 으로 **남은 글자가 없는지**까지 확인한다.
    이 확인이 없으면 B가 더 긴 경우를 놓친다.

5.  출력 문구가 고정되어 있으므로 형식을 그대로 맞춘다.

    ```py
    print('{} & {} are anagrams.'.format(data[0], data[1]))
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    d = {}
    data = stdin.readline().rstrip().split()

    for i in data[1]:
        if i not in d:
            d[i] = 1
        else:
            d[i] += 1
    tf = True
    for i in data[0]:
        if i not in d:
            tf = False
            break

        elif i in d:
            if d[i] > 0:
                d[i] -= 1
            else:
                tf = False
                break

    if tf and sum(d.values()) == 0:
        print('{} & {} are anagrams.'.format(data[0], data[1]))
    else:
        print('{} & {} are NOT anagrams.'.format(data[0], data[1]))
```

<br>

### 💾 느낀점

한 줄로 끝낼 수 있는 문제를 사전으로 직접 세어 봤는데, 덕분에 "남은 글자" 확인의 필요성이 눈에 보였다.
정렬 비교는 그 두 가지를 한꺼번에 처리해 주고 있었던 셈이다.
