---
author: ["Jxun-h"]
title: "[BOJ] 6764 Sounds fishy! with Python"
date: "2026-12-15 18:40:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6764" target="_blank">BOJ 6764 Sounds fishy!</a>

<br>

### 💡 조건

1.  **네 개의 수심 값**이 한 줄에 하나씩 주어진다.

2.  네 값이 **순증가하면 `Fish Rising`**, **순감소하면 `Fish Diving`**,
    **모두 같으면 `Fish At Constant Depth`** 를 출력한다.

3.  그 밖에는 `No Fish` 를 출력한다.

4.  수심은 양의 정수다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
10
12
13
```

#### 실행결과 1

```py
Fish Rising
```

<br>

### ⌨️ 문제 풀이

1.  네 값을 읽어 리스트에 담는다.

2.  모두 같은지는 **집합의 크기**로 확인했다. 크기가 1이면 값이 한 종류뿐이다.

    ```py
    if len(set(arr)) == 1:
        print('Fish At Constant Depth')
    ```

3.  그다음은 처음 두 값의 대소로 **증가인지 감소인지** 방향을 정하고,
    남은 값들이 그 방향을 유지하는지 확인한다.
    한 번이라도 어긋나면 `No Fish` 다.

4.  방향이 유지되는지 확인할 때 **바로 앞 값과 비교**해야 순증가·순감소가 된다.

5.  `all(a < b for a, b in zip(arr, arr[1:]))` 처럼 쓰면 분기 전체를 세 줄로 줄일 수 있다.

6.  제출한 코드는 읽은 값이 0 이하면 바로 `No Fish` 로 끝내는데,
    입력이 양의 정수라 실제로는 걸리지 않는 가지다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
for x in range(4):
    n = int(stdin.readline().rstrip())
    if n > 0:
        arr.append(n)
    else:
        print('No Fish')
        exit()

if len(set(arr)) == 1 and list(set(arr))[0] == 0:
    print('No Fish')

elif len(set(arr)) == 1:
    print('Fish At Constant Depth')

else:
    std = arr[0]
    if std > arr[1]:
        std = arr[1]
        for x in range(2, len(arr)):
            if std > arr[x]:
                std = arr[x]
                continue
            else:
                print('No Fish')
                exit()

        print('Fish Diving')

    elif std < arr[1]:
        std = arr[1]
        for x in range(2, len(arr)):
            if std < arr[x]:
                std = arr[x]
                continue
            else:
                print('No Fish')
                exit()

        print('Fish Rising')
    
    else:
        print('No Fish')
```

<br>

### 💾 느낀점

조건이 세 가지뿐인데도 방향을 정하고 유지 여부를 보는 구조라 분기가 길어졌다.
이웃한 쌍을 한꺼번에 비교하는 방법을 알고 나니, 같은 문제를 훨씬 짧게 쓸 수 있다는 것이 보였다.
