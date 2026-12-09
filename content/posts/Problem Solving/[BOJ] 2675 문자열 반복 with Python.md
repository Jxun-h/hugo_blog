---
author: ["Jxun-h"]
title: "[BOJ] 2675 문자열 반복 with Python"
date: "2026-12-09 09:57:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2675" target="_blank">BOJ 2675 문자열 반복</a>

<br>

### 💡 조건

1.  문자열 `S` 의 **각 문자를 R번 반복**해 새 문자열 `P` 를 만들어 출력한다.

2.  첫 번째 문자를 R번, 두 번째 문자를 R번 반복하는 식이다.

3.  테스트 케이스는 최대 1,000개이고, 각 줄에 R과 S가 공백으로 구분돼 주어진다.

4.  1 ≤ R ≤ 8 이고 S의 길이는 1 이상 20 이하다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3 ABC
5 /HTP
```

#### 실행결과 1

```py
AAABBBCCC
/////HHHHHTTTTTPPPPP
```

<br>

### ⌨️ 문제 풀이

1.  입력 한 줄을 `split()` 으로 나누면 반복 횟수와 문자열이 그대로 나온다.
    반복 횟수만 `int` 로 바꿔 둔다.

2.  문자열의 글자를 하나씩 돌면서 **문자에 정수를 곱해** 이어 붙인다.
    파이썬에서는 `'a' * 3` 이 `'aaa'` 가 되므로 반복문을 더 쓸 필요가 없다.

    ```py
    for i in b:
        ans += i * a
    print(ans)
    ```

3.  테스트 케이스마다 `ans` 를 빈 문자열로 초기화해야 앞 결과가 섞이지 않는다.

4.  한 줄씩 바로 출력하므로 결과를 따로 모아 둘 필요도 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    ans = ''
    a, b = stdin.readline().rstrip().split()
    a = int(a)
    for i in b:
        ans += i * a
    print(ans)
```

<br>

### 💾 느낀점

문자열에 곱셈이 되는 덕분에 "R번 반복"이라는 말이 코드에 그대로 적힌다.
기본 중의 기본 문제지만 테스트 케이스마다 누적 변수를 비우는 걸 빠뜨리면 바로 틀리는 유형이라 한 번 더 확인하게 됐다.
