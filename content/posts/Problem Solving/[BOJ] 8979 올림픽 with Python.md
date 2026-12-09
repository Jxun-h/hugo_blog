---
author: ["Jxun-h"]
title: "[BOJ] 8979 올림픽 with Python"
date: "2026-12-09 09:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/8979" target="_blank">BOJ 8979 올림픽</a>

<br>

### 💡 조건

1.  국가마다 금·은·동메달 수가 주어진다. **금이 많은 나라**가 위이고,
    금이 같으면 은, 금과 은이 같으면 동으로 비교한다.

2.  어떤 국가의 등수는 **(자신보다 더 잘한 나라 수) + 1** 이다.
    메달 수가 완전히 같으면 **공동 등수**가 되고, 그만큼 다음 등수는 건너뛴다.

3.  국가 K의 등수를 출력한다. N은 1,000 이하이다.

4.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 3
1 1 2 0
2 0 1 0
3 0 1 0
4 0 0 1
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
4 2
1 3 0 0
3 0 0 2
4 0 2 0
2 0 2 0
```

#### 실행결과 2

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  정렬 기준이 금 → 은 → 동이고 모두 내림차순이므로, 튜플에 **음수를 씌워** 한 번에 정렬한다.

    ```py
    arr.sort(key=lambda x: (-x[1], -x[2], -x[3]))
    ```

2.  앞에서부터 보면서 **직전 국가와 메달 수가 완전히 같으면 같은 등수**에 넣는다.

3.  다르면 등수를 올리는데, 이때 **앞 등수에 몇 나라가 있었는지만큼** 건너뛴다.
    공동 2등이 둘이면 다음은 4등이 되어야 하기 때문이다.

    ```py
    if len(grade[num]) > 1:
        num += len(grade[num])
    else:
        num += 1
    ```

4.  마지막에 K가 들어 있는 등수를 찾아 출력한다.

5.  사실 "나보다 잘한 나라 수 + 1"을 정의 그대로 세면 정렬 없이도 된다.
    N이 1,000이라 이중 반복으로도 충분하다. 다만 정렬 쪽이 기준을 한 줄로 적을 수 있어 깔끔하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, k = map(int, stdin.readline().split())
arr = []
for _ in range(n):
    arr.append(list(map(int, stdin.readline().split())))

arr.sort(key=lambda x: (-x[1], -x[2], -x[3]))
grade = {x: [] for x in range(1, 10001)}
num = 1
now = arr[0][1:]
grade[1].append(arr[0][0])

for i in range(1, n):
    score = arr[i][1:]
    if score == now:
        grade[num].append(arr[i][0])
    else:
        if len(grade[num]) > 1:
            num += len(grade[num])
        else:
            num += 1
        grade[num].append(arr[i][0])
        now = arr[i][1:]

    if k == arr[i][0]:
        break

for key, val in grade.items():
    if k in val:
        print(key)
        break
```

<br>

### 💾 느낀점

공동 등수 때문에 "등수를 건너뛴다"는 처리가 들어가는 것이 이 문제의 핵심이었다.
정의대로 세는 방법과 정렬하는 방법 둘 다 떠올려 보고 비교해 본 것이 도움이 됐다.
