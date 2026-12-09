---
author: ["Jxun-h"]
title: "[BOJ] 20540 연길이의 이상형 with Python"
date: "2026-12-09 10:42:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20540" target="_blank">BOJ 20540 연길이의 이상형</a>

<br>

### 💡 조건

1.  MBTI 네 글자가 대문자로 주어진다.

2.  **네 지표가 모두 반대인** 유형을 출력한다.

3.  지표는 E↔I, S↔N, T↔F, J↔P 로 짝을 이룬다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
ESTJ
```

#### 실행결과 1

```py
INFP
```

#### 예제 2

```py
INFP
```

#### 실행결과 2

```py
ESTJ
```

<br>

### ⌨️ 문제 풀이

1.  글자마다 짝이 정해져 있으므로 **사전 하나면 끝난다.**
    양방향을 모두 적어 두면 어느 쪽이 들어와도 바로 꺼낼 수 있다.

    ```py
    key = {
        'E': 'I', 'I': 'E', 'S': 'N', 'N': 'S',
        'T': 'F', 'F': 'T', 'J': 'P', 'P': 'J'
    }
    ```

2.  입력을 한 글자씩 돌면서 사전에서 꺼내 이어 붙인다.

    ```py
    for step in list(str(stdin.readline().rstrip())):
        result += key[step]
    ```

3.  자리마다 올 수 있는 글자가 정해져 있지만, 사전이 전부 담고 있어 자리를 구분할 필요가 없다.

4.  조건문으로 쓰면 여덟 갈래가 되는데, 사전으로 쓰면 표를 그대로 옮긴 모양이 된다.

5.  `rstrip()` 을 빠뜨리면 개행이 사전에 없어 바로 오류가 난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
key = {
    'E': 'I', 'I': 'E', 'S': 'N', 'N': 'S',
    'T': 'F', 'F': 'T', 'J': 'P', 'P': 'J'
}
result = ''
for step in list(str(stdin.readline().rstrip())):
    result += key[step]
print(result)
```

<br>

### 💾 느낀점

16가지 유형을 다 적을 필요 없이 **글자 단위로 뒤집으면** 된다는 걸 알아차리는 게 전부였다.
표가 있는 문제는 조건문보다 사전이 거의 항상 짧고, 표와 코드를 눈으로 대조하기도 쉬웠다.
