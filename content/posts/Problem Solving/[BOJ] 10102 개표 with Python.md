---
author: ["Jxun-h"]
title: "[BOJ] 10102 개표 with Python"
date: "2026-12-09 10:28:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10102" target="_blank">BOJ 10102 개표</a>

<br>

### 💡 조건

1.  심사위원의 수 V와, 각 심사위원이 `A` 와 `B` 중 누구에게 투표했는지가 주어진다.

2.  **표를 더 많이 받은 쪽**을 출력하고, 같으면 `Tie` 를 출력한다.

3.  V는 1 이상 15 이하다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6
ABBABB
```

#### 실행결과 1

```py
B
```

<br>

### ⌨️ 문제 풀이

1.  투표 결과가 한 줄짜리 문자열이므로 **각 글자가 몇 번 나왔는지**만 세면 된다.

2.  `count` 로 두 번 세면 반복문을 쓸 필요가 없다.

    ```py
    a, b = s.count('A'), s.count('B')
    ```

3.  두 수를 비교해 큰 쪽을 출력하고, 같으면 `Tie` 를 출력한다.

4.  심사위원 수 V는 읽기만 하고 쓰지 않는다.
    문자열의 길이가 곧 V이기 때문에 따로 쓸 일이 없다.

5.  첫 줄을 읽지 않고 넘어가면 둘째 줄이 밀리므로, 값을 안 쓰더라도 읽기는 해야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
n = int(stdin.readline())
s = stdin.readline().rstrip()
a, b = s.count('A'), s.count('B')
if a > b:
    print('A')
elif a < b:
    print('B')
else:
    print('Tie')
```

<br>

### 💾 느낀점

세어야 할 글자가 두 가지뿐이라 `count` 두 번으로 끝났다.
입력에 주어지지만 쓰지 않아도 되는 값이 있다는 점이 오히려 눈에 띄었던 문제였다.
