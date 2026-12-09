---
author: ["Jxun-h"]
title: "[BOJ] 3059 등장하지 않는 문자의 합 with Python"
date: "2026-12-09 10:13:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3059" target="_blank">BOJ 3059 등장하지 않는 문자의 합</a>

<br>

### 💡 조건

1.  대문자로만 이루어진 문자열 S가 주어진다.

2.  **S에 등장하지 않는 대문자**의 아스키 코드 값을 모두 더해 출력한다.

3.  대문자의 아스키 코드는 A가 65, Z가 90이다.

4.  테스트 데이터는 T개이고 각 문자열은 최대 1000글자다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
ABCDEFGHIJKLMNOPQRSTUVW
A
```

#### 실행결과 1

```py
267
1950
```

<br>

### ⌨️ 문제 풀이

1.  "등장하지 않는 것"은 **전체에서 등장한 것을 빼면** 된다.

2.  그래서 65부터 90까지를 담은 집합을 매번 새로 만들어 놓고 시작한다.

    ```py
    alphabet = {x for x in range(65, 91)}
    ```

3.  문자열의 글자를 하나씩 보며 `ord` 로 코드 값을 구해 집합에서 지운다.
    없는 값을 지워도 괜찮아야 하므로 `remove` 가 아니라 **`discard`** 를 쓴다.

    ```py
    alphabet.discard(ord(j))
    ```

4.  같은 글자가 여러 번 나와도 집합이라 한 번만 지워지고, 두 번째부터는 조용히 넘어간다.

5.  남은 값들이 곧 등장하지 않은 글자이므로 `sum` 으로 더해 출력한다.

6.  테스트 데이터마다 집합을 **다시 만들어야** 앞 줄의 결과가 섞이지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


for i in range(int(stdin.readline().rstrip())):
    alphabet = {x for x in range(65, 91)}
    for j in list(stdin.readline().rstrip()):
        alphabet.discard(ord(j))

    print(sum(alphabet))
```

<br>

### 💾 느낀점

"없는 것"을 직접 찾기보다 전부 넣어 두고 있는 것을 지우는 쪽이 훨씬 간단했다.
`discard` 가 없는 값을 지워도 오류를 내지 않는다는 점 덕분에 조건문이 하나도 필요 없었다.
