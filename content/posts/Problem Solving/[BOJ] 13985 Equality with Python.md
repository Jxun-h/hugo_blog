---
author: ["Jxun-h"]
title: "[BOJ] 13985 Equality with Python"
date: "2026-12-09 10:35:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13985" target="_blank">BOJ 13985 Equality</a>

<br>

### 💡 조건

1.  `a + b = c` 형태의 문자열이 한 줄 주어진다.

2.  덧셈이 **맞으면 `YES`**, 틀리면 `NO` 를 출력한다.

3.  a, b, c는 한 자리 양의 정수이고, 입력은 정확히 9글자다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 + 2 = 3
```

#### 실행결과 1

```py
YES
```

#### 예제 2

```py
2 + 2 = 5
```

#### 실행결과 2

```py
NO
```

<br>

### ⌨️ 문제 풀이

1.  입력이 `3 + 4 = 7` 처럼 **거의 파이썬 식**이다.
    딱 한 군데, 등호가 하나라는 점만 다르다.

2.  그래서 `=` 를 `==` 로 바꾸면 그대로 참·거짓을 묻는 식이 된다.

    ```py
    st = stdin.readline().rstrip().replace('=', '==')
    ```

3.  바꾼 식을 `eval` 에 넘기면 참이나 거짓이 돌아온다.

    ```py
    if eval(st):
        print('YES')
    ```

4.  입력에 등호가 하나뿐임이 보장되므로 `replace` 가 다른 곳을 건드릴 걱정이 없다.

5.  숫자를 떼어 내 정수로 바꾸고 비교하는 과정이 통째로 사라진다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
st = stdin.readline().rstrip().replace('=', '==')

if eval(st):
    print('YES')
else:
    print('NO')
```

<br>

### 💾 느낀점

입력 형식이 고정돼 있다는 조건 덕분에 글자 하나를 바꿔 식으로 만드는 방법이 통했다.
파싱을 하지 않고 넘기는 방식이라, 형식이 조금만 달랐다면 못 쓸 방법이기도 했다.
