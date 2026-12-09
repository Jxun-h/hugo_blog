---
author: ["Jxun-h"]
title: "[BOJ] 11005 진법 변환 2 with Python"
date: "2026-12-09 17:00:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11005" target="_blank">BOJ 11005 진법 변환 2</a>

<br>

### 💡 조건

1.  10진법 수 N과 진법 B가 주어진다. (2 ≤ B ≤ 36, N ≤ 10억)

2.  N을 **B진법으로 바꿔** 출력한다.

3.  10을 넘는 자리는 알파벳 대문자로 표시한다. (A: 10, B: 11, ..., Z: 35)

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
60466175 36
```

#### 실행결과 1

```py
ZZZZZ
```

<br>

### ⌨️ 문제 풀이

1.  진법 변환은 **N을 B로 나눈 나머지를 모으고, 몫으로 계속 나누는** 과정이다.

2.  나머지를 문자로 바꾸는 표를 문자열 하나로 만들어 두면 인덱스 접근만으로 끝난다.

    ```py
    string = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ'
    ```

3.  N이 0이 될 때까지 나머지를 이어 붙이고 몫으로 갱신한다.

    ```py
    while a != 0:
        ans += str(string[a % b])
        a //= b
    ```

4.  이렇게 모으면 **낮은 자리부터** 쌓이므로 마지막에 `[::-1]` 로 뒤집어 출력한다.

5.  B가 36까지라 표의 길이도 36이면 충분하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b = map(int, stdin.readline().split())
string = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ'
ans = ''

while a != 0:
    ans += str(string[a % b])
    a //= b

print(ans[::-1])
```

<br>

### 💾 느낀점

나머지를 모아 뒤집는다는 절차 자체는 간단한데, 문자 변환표를 문자열로 두는 방법이 깔끔해서 기억에 남았다.
자리를 리스트로 모아 `join` 하는 방식과 결과는 같지만, 이쪽이 줄 수가 더 적었다.
