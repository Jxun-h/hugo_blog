---
author: ["Jxun-h"]
title: "[BOJ] 2743 단어 길이 재기 with Python"
date: "2026-12-09 10:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2743" target="_blank">BOJ 2743 단어 길이 재기</a>

<br>

### 💡 조건

1.  알파벳으로만 이루어진 단어를 입력받아 **그 길이**를 출력한다.

2.  단어는 영어 소문자와 대문자로만 이루어지고 길이는 최대 100이다.

3.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
pulljima
```

#### 실행결과 1

```py
8
```

<br>

### ⌨️ 문제 풀이

1.  읽어서 길이를 재면 끝이다.

2.  다만 `stdin.readline()` 은 **줄 끝의 개행 문자까지** 가져온다.
    그대로 `len` 을 재면 실제보다 1이 크게 나온다.

3.  그래서 `rstrip()` 으로 뒤쪽 공백과 개행을 떼어 낸 뒤 길이를 잰다.

    ```py
    print(len(stdin.readline().rstrip()))
    ```

4.  입력이 한 줄뿐이라 반복문도 필요 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

print(len(stdin.readline().rstrip()))
```

<br>

### 💾 느낀점

한 줄짜리 문제지만 `readline` 이 개행을 포함한다는 걸 모르면 답이 1씩 어긋난다.
입력을 받는 방식이 결과에 바로 영향을 준다는 걸 다시 확인한 문제였다.
