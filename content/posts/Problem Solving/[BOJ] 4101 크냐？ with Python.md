---
author: ["Jxun-h"]
title: "[BOJ] 4101 크냐？ with Python"
date: "2026-12-15 18:18:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4101" target="_blank">BOJ 4101 크냐?</a>

<br>

### 💡 조건

1.  두 양의 정수가 한 줄에 주어진다.

2.  **첫 번째 수가 두 번째 수보다 크면 Yes**, 아니면 No를 출력한다.

3.  두 수는 100만 이하이고, 마지막 줄에는 **0 0** 이 주어진다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 19
4 4
23 14
0 0
```

#### 실행결과 1

```py
No
No
Yes
```

<br>

### ⌨️ 문제 풀이

1.  입력 줄 수가 주어지지 않고 끝을 알리는 줄이 따로 있으므로, 무한 반복으로 읽는다.

2.  두 수가 모두 0이면 멈춘다.

    ```py
    if a == 0 and b == 0:
        break
    ```

3.  "크면 Yes"이므로 같을 때는 No다. `>` 와 `>=` 를 헷갈리면 바로 틀린다.

4.  두 수는 양의 정수라 종료 줄과 데이터가 섞일 일이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


while 1:
    a, b = map(int, stdin.readline().rstrip().split())

    if a == 0 and b == 0:
        break

    else:
        if a > b:
            print('Yes')
        else:
            print('No')
```

<br>

### 💾 느낀점

비교 하나가 전부지만, 같은 경우가 어느 쪽에 들어가는지 문장을 다시 읽고 확인했다.
종료 조건이 있는 입력 형식은 이제 익숙해져서 틀에 맞춰 쓰게 된다.
