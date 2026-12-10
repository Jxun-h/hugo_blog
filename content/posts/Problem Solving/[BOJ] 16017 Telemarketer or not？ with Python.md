---
author: ["Jxun-h"]
title: "[BOJ] 16017 Telemarketer or not？ with Python"
date: "2026-12-10 09:35:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16017" target="_blank">BOJ 16017 Telemarketer or not?</a>

<br>

### 💡 조건

1.  전화번호 뒷자리 네 개가 **한 줄에 하나씩** 주어진다.

2.  첫 번째 숫자가 **8 또는 9**, 마지막 숫자가 **8 또는 9**, **두 번째와 세 번째가 같으면** 텔레마케터 번호다.

3.  텔레마케터 번호면 `ignore`, 아니면 `answer` 를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9
6
6
8
```

#### 실행결과 1

```py
ignore
```

#### 예제 2

```py
5
6
6
8
```

#### 실행결과 2

```py
answer
```

<br>

### ⌨️ 문제 풀이

1.  조건이 세 개이고 **모두 만족해야** 하므로 `and` 로 묶으면 된다.

    ```py
    if arr[0] in [8, 9] and arr[1] == arr[2] and arr[3] in [8, 9]:
        print('ignore')
    ```

2.  "8 또는 9" 는 `in [8, 9]` 로 적으면 조건이 짧아진다.

3.  네 숫자가 한 줄에 하나씩 들어오므로 네 번 읽어 리스트에 담았다.

4.  하나라도 어긋나면 전화를 받아야 하므로 `else` 에서 `answer` 를 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
for _ in range(4):
    arr.append(int(stdin.readline()))

if arr[0] in [8, 9] and arr[1] == arr[2] and arr[3] in [8, 9]:
    print('ignore')
else:
    print('answer')
```

<br>

### 💾 느낀점

조건을 세 개 묶는 문제라, 문제 문장을 그대로 코드로 옮기면 끝났다.
"또는" 을 `in` 으로 적는 방식은 값이 몇 개 없을 때 특히 읽기 좋다.
