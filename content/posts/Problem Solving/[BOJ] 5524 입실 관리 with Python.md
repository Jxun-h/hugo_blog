---
author: ["Jxun-h"]
title: "[BOJ] 5524 입실 관리 with Python"
date: "2026-12-09 10:13:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5524" target="_blank">BOJ 5524 입실 관리</a>

<br>

### 💡 조건

1.  입실 기록에 대문자와 소문자가 섞여 있다.

2.  기록된 이름을 모두 **소문자로 바꿔** 한 줄에 하나씩 출력한다.

3.  N은 100 이하이고 이름은 1글자 이상 20글자 이하다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
WatanabE
ITO
YamaMoto
```

#### 실행결과 1

```py
watanabe
ito
yamamoto
```

#### 예제 2

```py
4
SUZUKI
tanaka
tAkAhAshi
SuZuKi
```

#### 실행결과 2

```py
suzuki
tanaka
takahashi
suzuki
```

<br>

### ⌨️ 문제 풀이

1.  바꿀 규칙이 "전부 소문자"뿐이라 `lower()` 한 번이면 된다.

2.  줄 수만큼 돌면서 읽고 바로 출력한다.

    ```py
    for _ in range(int(stdin.readline())):
        print(stdin.readline().rstrip().lower())
    ```

3.  `rstrip()` 을 먼저 걸어 개행을 떼고 `lower()` 를 붙였다.
    순서를 바꿔도 결과는 같지만, 읽은 값을 정리한 뒤 변환하는 쪽이 읽기 편하다.

4.  같은 이름이 여러 번 나와도 그대로 다 출력하면 되므로 중복 처리는 필요 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
for _ in range(int(stdin.readline())):
    print(stdin.readline().rstrip().lower())
```

<br>

### 💾 느낀점

문제의 설명은 길지만 실제로 할 일은 한 줄이었다.
조건을 다 읽고 나서 "결국 무엇을 하면 되는가"로 줄여 보는 습관이 도움이 됐다.
