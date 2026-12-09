---
author: ["Jxun-h"]
title: "[BOJ] 11718 그대로 출력하기 with Python"
date: "2026-12-09 10:35:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11718" target="_blank">BOJ 11718 그대로 출력하기</a>

<br>

### 💡 조건

1.  입력받은 대로 그대로 출력한다.

2.  입력은 최대 100줄이고 각 줄은 100글자를 넘지 않는다.

3.  **빈 줄은 주어지지 않고**, 각 줄은 공백으로 시작하거나 끝나지 않는다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
Hello
Baekjoon
Online Judge
```

#### 실행결과 1

```py
Hello
Baekjoon
Online Judge
```

<br>

### ⌨️ 문제 풀이

1.  줄 수가 주어지지 않으므로 **언제 끝나는지**를 스스로 판단해야 한다.

2.  빈 줄이 주어지지 않는다고 했으므로, **빈 문자열이 오면 입력이 끝난 것**이다.

    ```py
    st = stdin.readline().rstrip()
    if st != '':
        arr.append(st)
    else:
        break
    ```

3.  `readline()` 은 입력이 끝나면 빈 문자열을 돌려준다.
    `rstrip()` 을 건 뒤 비어 있는지 보면 두 경우가 같은 조건으로 묶인다.

4.  읽은 줄을 리스트에 모아 두었다가 마지막에 한 번에 출력한다.

    ```py
    print('\n'.join(arr))
    ```

5.  줄마다 출력하는 것보다 모아서 한 번에 내보내는 쪽이 입출력 횟수가 줄어든다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
while 1:
    st = stdin.readline().rstrip()
    if st != '':
        arr.append(st)
    else:
        break

print('\n'.join(arr))
```

<br>

### 💾 느낀점

"그대로 출력"이라는 말보다 **입력의 끝을 어떻게 아는가**가 실제 문제였다.
빈 줄이 없다는 조건 덕분에 끝 판정이 한 줄로 끝났다.
