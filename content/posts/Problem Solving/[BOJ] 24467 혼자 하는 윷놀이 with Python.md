---
author: ["Jxun-h"]
title: "[BOJ] 24467 혼자 하는 윷놀이 with Python"
date: "2026-12-22 09:25:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "시뮬레이션", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24467" target="_blank">BOJ 24467 혼자 하는 윷놀이</a>

<br>

### 💡 조건

1.  오른쪽 아래 출발점에서 시작해 **10번의 차례 안에** 말 하나가 윷판을 한 바퀴 돌아 출발점을 지나 **완주**하면 승리(`WIN`), 못 하면 패배(`LOSE`)한다.

2.  각 줄에 길이 4의 `0`(뒷면)/`1`(앞면) 문자열이 주어지며, 뒷면 개수에 따라 도(1)·개(2)·걸(3)·윷(4)·모(5, 모두 앞면)만큼 전진한다. **윷이나 모가 나오면 같은 차례에 한 번 더 던진다.**

3.  말이 분기점(오른쪽 위, 왼쪽 위, 중앙)에 정확히 멈추면 지름길로 이동하며, 완주 여부에 따라 `WIN` 또는 `LOSE` 를 출력한다.

4.  **구현, 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1111
0011
1111
0011
1111
0011
1111
0011
1111
0011
1111
0011
1111
0011
1111
0011
1111
0011
1111
0011
```

#### 실행결과 1

```py
WIN
```

#### 예제 2

```py
0110
0011
1010
1101
0011
1101
1010
1010
0111
1101
```

#### 실행결과 2

```py
LOSE
```

<br>

### ⌨️ 문제 풀이

1.  윷판 그래프를 따로 만들지 않고, **완주까지 남은 칸 수 `pos = 21`**(바깥 둘레 20칸 + 완주 1칸)에서 이동 칸 수만큼 차감하는 방식으로 시뮬레이션한다.

2.  차례 제한은 `limit = 10` 으로 두고 매 던지기마다 `cnt += 1` 을 증가시키되, 윷(`b == 4`)이나 모(`f == 4`)가 나오면 추가 던지기가 주어지므로 `limit += 1` 로 총 던지기 허용 횟수를 늘려 준다.

3.  지름길 분기는 **남은 거리를 줄여 주는 방식**으로 처리한다. 오른쪽 위 분기점으로 진입했는지 여부만 `dist` 플래그로 구분한다.  
    - 오른쪽 위 모서리(`pos == 16`): 대각선 지름길로 진입하면 4칸 단축되므로 `pos -= 4`, `dist = True` (남은 거리 12).  
    - 왼쪽 위 모서리(`pos == 11 and not dist`): 바깥 길을 따라온 경우 대각선 지름길로 4칸 단축되므로 `pos -= 4` (남은 거리 7).  
    - 중앙(`pos == 9 and dist`): 첫 번째 대각선에서 3칸 이동해 중앙에 멈춘 경우 오른쪽 아래로 바로 내려가 5칸 단축되므로 `pos -= 5` (남은 거리 4).

    ```py
    if pos == 16:
        pos -= 4
        dist = True
    elif pos == 11 and not dist:
        pos -= 4
    elif pos == 9 and dist:
        pos -= 5
    ```

4.  10턴이 끝날 때까지 한 번이라도 `pos <= 0` 에 도달하면 `win_tf = True` 로 표시하고, 최종적으로 `WIN` 또는 `LOSE` 를 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

pos = 21
limit = 10
cnt = 0
dist = False
win_tf = False

while cnt < limit:
    cnt += 1

    s = stdin.readline().rstrip()
    f = s.count('1')
    b = s.count('0')

    if b == 1:
        pos -= 1
    elif b == 2:
        pos -= 2
    elif b == 3:
        pos -= 3
    elif b == 4:
        pos -= 4
        limit += 1
    elif f == 4:
        pos -= 5
        limit += 1

    if pos == 16:
        pos -= 4
        dist = True
    elif pos == 11 and not dist:
        pos -= 4
    elif pos == 9 and dist:
        pos -= 5

    if pos <= 0:
        win_tf = True

if win_tf:
    print("WIN")
else:
    print("LOSE")
```

<br>

### 💾 느낀점

윷판의 네 경로를 그래프나 인덱스로 일일이 연결하지 않고, 완주까지 남은 칸 수 `pos = 21` 에서 분기점마다 단축되는 칸 수만 빼는 방식으로 압축하니 코드가 훨씬 간결해졌다.
오른쪽 위 대각선 위에서의 `pos == 11` 과 바깥 길 왼쪽 위 모서리의 `pos == 11` 을 `dist` 플래그 하나로 깔끔하게 구분한 점이 포인트였다.
