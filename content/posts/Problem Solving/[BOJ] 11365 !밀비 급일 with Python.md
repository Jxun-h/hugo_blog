---
author: ["Jxun-h"]
title: "[BOJ] 11365 !밀비 급일 with Python"
date: "2026-12-09 10:30:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11365" target="_blank">BOJ 11365 !밀비 급일</a>

<br>

### 💡 조건

1.  암호가 한 줄에 하나씩 주어지고, **뒤집으면 해독**된다.

2.  마지막 줄에는 `END` 가 주어지며 **해독하지 않는다.**

3.  암호의 길이는 500을 넘지 않는다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
!edoc doog a tahW
noitacitsufbo
erafraw enirambus detcirtsernu yraurbeF fo tsrif eht no nigeb ot dnetni eW
lla sees rodroM fo drol eht ,ssertrof sih nihtiw delaecnoC
END
```

#### 실행결과 1

```py
What a good code!
obfustication
We intend to begin on the first of February unrestricted submarine warfare
Concealed within his fortress, the lord of Mordor sees all
```

<br>

### ⌨️ 문제 풀이

1.  줄 전체를 뒤집어야 하는데, 이 코드는 **단어 순서를 뒤집고 각 단어도 뒤집는** 두 단계로 나눠 처리한다.

2.  먼저 `split()` 으로 단어를 나누고 `reverse()` 로 **순서를 뒤집는다.**

    ```py
    data = data.split()
    data.reverse()
    ```

3.  그 다음 단어마다 슬라이싱으로 글자를 뒤집어 출력한다.

    ```py
    print(data[i][::-1], end=' ')
    ```

4.  단어 순서와 단어 안의 글자를 모두 뒤집으면 줄 전체를 뒤집은 것과 같아진다.

5.  단어 사이는 `end=' '` 로 띄우고, 한 줄이 끝나면 `print()` 로 줄을 바꾼다.

6.  입력의 끝은 줄 수가 아니라 `END` 로 판단하므로 `while` 로 돌다가 만나면 멈춘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    data = stdin.readline().rstrip()
    if data == 'END':
        break
    data = data.split()

    data.reverse()

    for i in range(len(data)):
        print(data[i][::-1], end=' ')
    print()
```

<br>

### 💾 느낀점

문자열 전체를 한 번에 뒤집어도 되는 문제인데, 단어 순서와 글자를 따로 뒤집어도 결과가 같다는 점이 재미있었다.
두 번 뒤집는 과정이 서로 상쇄되지 않고 합쳐진다는 걸 눈으로 확인한 셈이다.
