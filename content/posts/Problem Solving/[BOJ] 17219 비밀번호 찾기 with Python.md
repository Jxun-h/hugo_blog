---
author: ["Jxun-h"]
title: "[BOJ] 17219 비밀번호 찾기 with Python"
date: "2026-12-15 22:30:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "해시", "자료 구조", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17219" target="_blank">BOJ 17219 비밀번호 찾기</a>

<br>

### 💡 조건

1.  사이트 주소와 비밀번호 쌍이 N개 주어진다.

2.  질의로 주어지는 **사이트 주소의 비밀번호**를 출력한다.

3.  N과 M은 100,000 이하다.

4.  **해시, 자료구조 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
16 4
noj.am IU
acmicpc.net UAENA
startlink.io THEKINGOD
google.com ZEZE
nate.com VOICEMAIL
naver.com REDQUEEN
daum.net MODERNTIMES
utube.com BLACKOUT
zum.com LASTFANTASY
dreamwiz.com RAINDROP
hanyang.ac.kr SOMEDAY
dhlottery.co.kr BOO
duksoo.hs.kr HAVANA
hanyang-u.ms.kr OBLIVIATE
yd.es.kr LOVEATTACK
mcc.hanyang.ac.kr ADREAMER
startlink.io
acmicpc.net
noj.am
mcc.hanyang.ac.kr
```

#### 실행결과 1

```py
THEKINGOD
UAENA
IU
ADREAMER
```

<br>

### ⌨️ 문제 풀이

1.  주소를 키, 비밀번호를 값으로 하는 **딕셔너리**를 만든다.

    ```py
    d[a] = b
    ```

2.  질의마다 바로 꺼내면 된다.

    ```py
    print(d[stdin.readline().rstrip()])
    ```

3.  리스트에서 찾으면 질의마다 전체를 훑어 N × M이 되는데, 딕셔너리는 상수 시간이다.

4.  입력이 20만 줄이라 `sys.stdin` 으로 읽는다.

5.  주소가 중복되지 않는다고 했으므로 덮어쓰기를 걱정하지 않아도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
d = {}
for _ in range(n):
    a, b = stdin.readline().split()
    d[a] = b

for _ in range(m):
    print(d[stdin.readline().rstrip()])
```

<br>

### 💾 느낀점

자료구조 하나를 고르는 것으로 끝나는 문제라, 해시의 쓸모를 확인하기에 좋았다.
입력이 많을 때는 읽는 속도도 함께 챙겨야 한다는 점이 이런 문제에서 드러난다.
