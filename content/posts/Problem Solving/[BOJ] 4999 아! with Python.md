---
author: ["Jxun-h"]
title: "[BOJ] 4999 아! with Python"
date: "2026-12-09 10:19:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4999" target="_blank">BOJ 4999 아!</a>

<br>

### 💡 조건

1.  첫째 줄은 재환이가 낼 수 있는 가장 긴 `aaah`, 둘째 줄은 의사가 원하는 `aah` 다.

2.  재환이가 **의사가 원하는 길이만큼 낼 수 있으면** `go`, 아니면 `no` 를 출력한다.

3.  두 문자열은 `a` 와 `h` 로만 이루어지고 `h` 는 항상 마지막에 하나만 온다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
aaah
aaaaah
```

#### 실행결과 1

```py
no
```

#### 예제 2

```py
aaah
ah
```

#### 실행결과 2

```py
go
```

<br>

### ⌨️ 문제 풀이

1.  두 문자열 모두 `a` 가 몇 개든 `h` 는 끝에 하나뿐이다.
    그러니 `a` 의 개수를 세는 것과 **전체 길이를 비교하는 것이 같다.**

2.  그래서 길이만 비교하면 끝난다.
    재환이 쪽이 더 짧으면 요구를 못 채우는 것이므로 `no` 다.

    ```py
    if len(stdin.readline().rstrip()) < len(stdin.readline().rstrip()):
        print('no')
    else:
        print('go')
    ```

3.  조건식 안에서 두 줄을 읽는데, **왼쪽부터 평가**되므로 첫 줄이 재환이 쪽으로 들어간다.

4.  길이가 같으면 딱 맞게 낼 수 있는 것이므로 `go` 다.
    그래서 비교 연산자를 `<` 로 두고 나머지를 `else` 로 묶었다.

5.  `rstrip()` 을 양쪽에 모두 걸어야 개행 때문에 길이가 어긋나지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

if len(stdin.readline().rstrip()) < len(stdin.readline().rstrip()):
    print('no')
else:
    print('go')
```

<br>

### 💾 느낀점

`a` 의 개수를 세려다가, `h` 가 양쪽 모두 하나씩이라 길이 비교로 대체된다는 걸 알고 나니 조건문 하나로 끝났다.
세어야 할 것과 이미 알고 있는 것을 구분하면 할 일이 줄어든다는 걸 보여주는 문제였다.
