---
author: ["Jxun-h"]
title: "[BOJ] 1107 리모컨 with Python"
date: "2026-12-15 21:18:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1107" target="_blank">BOJ 1107 리모컨</a>

<br>

### 💡 조건

1.  리모컨에는 숫자 버튼 0~9와 **+, -** 가 있고, 일부 숫자 버튼이 **고장**났다.

2.  현재 채널은 **100**이고, 목표 채널 **N**으로 가려 한다.

3.  버튼을 **최소 몇 번** 눌러야 하는지 출력한다. N은 500,000 이하다.

4.  **브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5457
3
6 7 8
```

#### 실행결과 1

```py
6
```

#### 예제 2

```py
100
5
0 1 2 3 4
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
500000
8
0 2 3 4 6 7 8 9
```

#### 실행결과 3

```py
11117
```

#### 예제 4

```py
100
3
1 0 5
```

#### 실행결과 4

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  방법은 두 가지다.
    **+/-만 눌러 100에서 이동**하거나, **어떤 채널을 직접 입력한 뒤 +/-로 조정**하는 것이다.

2.  첫 번째 방법의 횟수는 `|100 - N|` 이다. 이것을 기본값으로 둔다.

    ```py
    res = abs(now_chan - int(n))
    ```

3.  두 번째 방법은 **누를 수 있는 숫자만으로 만들 수 있는 채널**을 모두 확인한다.
    그 채널의 자릿수만큼 누르고, 목표까지의 차이만큼 +/-를 누른다.

    ```py
    res = min(res, abs(channel - int(n)) + len(str(channel)))
    ```

4.  목표가 50만이어도 **100만까지** 확인한다. 목표보다 큰 채널에서 내려오는 쪽이 짧을 수 있기 때문이다.

5.  각 채널이 만들 수 있는 수인지는 자릿수를 하나씩 확인한다.

6.  채널 0에서 -를 눌러도 변하지 않지만, 최솟값을 찾는 과정에서 그런 경로는 선택되지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = stdin.readline().rstrip()
m = int(stdin.readline())
d = set(stdin.readline().split())
button = set(str(x) for x in range(10))
if m > 0:
    button -= d

now_chan = 100
res = abs(now_chan - int(n))

for channel in range(1000000):
    for j in range(len(str(channel))):
        if str(channel)[j] not in button:
            break
        elif len(str(channel)) - 1 == j:
            res = min(res, abs(channel - int(n)) + len(str(channel)))

print(res)
```

<br>

### 💾 느낀점

"직접 입력한 뒤 +/-로 맞춘다"는 두 단계 구조를 알아차리는 것이 첫 관문이었다.
확인 범위를 목표보다 넉넉히 잡아야 한다는 점은 예제만으로는 드러나지 않아서, 위아래 양쪽을 생각해 봐야 했다.
