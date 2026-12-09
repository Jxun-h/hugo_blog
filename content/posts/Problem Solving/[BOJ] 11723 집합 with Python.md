---
author: ["Jxun-h"]
title: "[BOJ] 11723 집합 with Python"
date: "2026-12-09 17:15:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "집합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11723" target="_blank">BOJ 11723 집합</a>

<br>

### 💡 조건

1.  비어 있는 공집합 S에 대해 아래 연산을 수행한다. (1 ≤ x ≤ 20)

2.  `add x` 는 x를 추가하고, 이미 있으면 무시한다. `remove x` 는 x를 제거하고, 없으면 무시한다.

3.  `check x` 는 x가 있으면 1, 없으면 0을 출력한다. `toggle x` 는 있으면 지우고 없으면 넣는다.

4.  `all` 은 S를 {1, 2, ..., 20} 으로, `empty` 는 공집합으로 바꾼다.

5.  연산의 수 M은 **3,000,000** 까지다.

6.  **구현, 집합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
26
add 1
add 2
check 1
check 2
check 3
remove 2
check 1
check 2
toggle 3
check 1
check 2
check 3
check 4
all
check 10
check 20
toggle 10
remove 20
check 10
check 20
empty
check 1
toggle 1
check 1
toggle 1
check 1
```

#### 실행결과 1

```py
1
1
0
1
0
1
0
1
0
1
1
0
0
0
1
0
```

<br>

### ⌨️ 문제 풀이

1.  원소가 20개뿐이고 중복이 없으므로 **집합(set)** 을 그대로 쓰면 각 연산이 한 줄로 끝난다.

2.  `all` 에 쓸 집합은 미리 만들어 두고, 필요할 때 `copy()` 해서 넘긴다.
    그대로 대입하면 같은 집합을 가리켜 이후 연산이 원본까지 바꾼다.

3.  입력을 `split()` 한 **길이로 연산을 먼저 갈랐다.**
    인자가 있는 연산은 길이가 2, `all` 과 `empty` 는 1이다.

    ```py
    command = stdin.readline().split()
    if len(command) == 2:
        a, b = command
    ```

4.  `check` 는 **차집합의 크기**로 판단했다. `{b} - res` 가 비어 있지 않으면 S에 없다는 뜻이다.

    ```py
    print(0) if len({b} - res) else print(1)
    ```

5.  `toggle` 도 같은 방식으로, `res - {b}` 의 크기가 줄었는지 보고 있으면 빼고 없으면 넣는다.

6.  M이 300만까지라 입력은 `stdin.readline` 으로 받았다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

res = set()
all = set([x for x in range(1, 21)])
for _ in range(int(stdin.readline())):
    command = stdin.readline().split()
    if len(command) == 2:
        a, b = command
        b = int(b)
        if a == 'add':
            res.add(b)

        elif a == 'check':
            print(0) if len({b} - res) else print(1)

        elif a == 'remove':
            res -= {b}

        elif a == 'toggle':
            if len(res - {b}) != len(res):
                res -= {b}
            else:
                res.add(b)

    elif command[0] == 'all':
        res = all.copy()

    elif command[0] == 'empty':
        res.clear()
```

<br>

### 💾 느낀점

집합 연산을 그대로 옮기면 되는 문제라, 어떤 자료구조를 고르느냐가 곧 풀이였다.
차집합의 크기로 포함 여부를 보는 방식은 `in` 연산자보다 돌아가지만, 집합 연산으로 통일된다는 점은 나쁘지 않았다.
