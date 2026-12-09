---
author: ["Jxun-h"]
title: "[BOJ] 18409 母音を数える (Counting Vowels) with Python"
date: "2026-12-09 10:42:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18409" target="_blank">BOJ 18409 母音を数える (Counting Vowels)</a>

<br>

### 💡 조건

1.  길이가 N인 소문자 문자열 S가 주어진다.

2.  **모음(a, i, u, e, o)의 개수**를 모두 더해 출력한다.

3.  첫 줄에 N, 둘째 줄에 S가 주어진다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8
joiyosen
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
6
bitaro
```

#### 실행결과 2

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  찾을 글자가 다섯 개뿐이라 **모음마다 `count` 를 한 번씩** 부르면 된다.

    ```py
    m = ['i', 'u', 'e', 'o', 'a']
    for i in m:
        answer += s.count(i)
    ```

2.  글자를 하나씩 돌며 모음인지 확인하는 방법보다 적는 양이 적다.

3.  문자열이 소문자로만 이루어져 있어 대소문자를 맞출 필요가 없다.

4.  첫 줄의 N은 읽어서 버린다.
    문자열의 길이가 곧 N이라 계산에 쓸 일이 없지만, **읽지 않으면 둘째 줄이 밀린다.**

5.  일본어로 된 문제라 지문을 읽는 데 시간이 걸렸지만, 요구 사항은 모음 세기 하나였다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

m = ['i', 'u', 'e', 'o', 'a']
n = int(stdin.readline())
s = stdin.readline().rstrip()
answer = 0
for i in m:
    answer += s.count(i)
print(answer)
```

<br>

### 💾 느낀점

문제 설명이 일본어로 되어 있어서 입출력 형식부터 확인했다.
풀이는 익숙한 모음 세기였고, 쓰지 않는 입력도 읽어 두어야 한다는 점만 평소처럼 챙기면 됐다.
