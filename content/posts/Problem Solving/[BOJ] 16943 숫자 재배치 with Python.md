---
author: ["Jxun-h"]
title: "[BOJ] 16943 숫자 재배치 with Python"
date: "2026-12-08 09:06:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16943" target="_blank">BOJ 16943 숫자 재배치</a>

<br>

### 💡 조건

1.  두 정수 **A와 B** 가 있을 때, **A에 포함된 숫자의 순서를 섞어서** 새로운 수 C를 만들려고 한다.  
    즉 C는 A의 **순열 중 하나**가 되어야 한다.

2.  가능한 C 중에서 **B보다 작으면서 가장 큰 값**을 구한다.

3.  **C는 0으로 시작하면 안 된다.**

4.  첫째 줄에 두 정수 A와 B가 주어진다. (1 ≤ A, B < 10⁹)

5.  그러한 C가 없는 경우에는 **-1** 을 출력한다.

6.  **백트래킹, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1234 3456
```

#### 실행결과 1

```py
3421
```

#### 예제 2

```py
1000 5
```

#### 실행결과 2

```py
-1
```

#### 예제 3

```py
789 123
```

#### 실행결과 3

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  A가 최대 10자리라 순열을 전부 만들면 10! = 362만 가지다. 그냥 만들어도 되지만 더 좋은 방법이 있다.

2.  **큰 숫자부터 앞자리에 붙여 나가면서, 가능성이 없으면 바로 끊는다.**  
    그러면 **처음 완성되는 수가 곧 답**이다.

3.  그래서 자릿수를 **내림차순으로 정렬**해 두고 앞에서부터 시도한다.

    ```py
    a = sorted(list(a), reverse=True)
    ```

4.  가지치기가 핵심이다. 지금까지 만든 `s` 뒤에 **남은 자리를 전부 0으로 채운 값**이 B 이상이면,  
    어떻게 채워도 B보다 작아질 수 없으므로 포기한다.

    ```py
    if int(b) < int(s + '0' * (len(a) - len(s))):
        return
    ```

5.  이 한 줄 덕분에 큰 숫자부터 붙이면서도 탐색이 금방 끝난다.

6.  같은 숫자가 여러 번 나올 수 있으므로 **남은 개수 사전 `used`** 로 관리한다.

7.  **첫 자리에 0을 쓸 수 없다**는 조건을 조건문에 같이 넣었다.

    ```py
    if used[a[i]] > 0 and not (s == '' and a[i] == '0'):
    ```

8.  자리를 다 채우면 그게 가장 큰 답이므로 출력하고 `exit()` 로 끝낸다.

9.  끝까지 못 찾으면 `solve` 가 `None` 을 돌려주므로 -1 을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(10 ** 6)


a, b = stdin.readline().rstrip().split()
a = sorted(list(a), reverse=True)
used = {}

for i in a:
    if i not in used:
        used[i] = 1
    else:
        used[i] += 1


def solve(cnt, s):
    if int(b) < int(s + '0' * (len(a) - len(s))):
        return

    if cnt == len(a):
        print(s)
        exit()

    for i in range(len(a)):
        if used[a[i]] > 0 and not (s == '' and a[i] == '0'):
            used[a[i]] -= 1
            solve(cnt + 1, s + a[i])
            used[a[i]] += 1


if solve(0, '') is None:
    print(-1)
```

<br>

### 💾 느낀점

1.  **큰 것부터 시도하고 처음 성공한 것이 답**이라는 구조를 또 썼다.  
    "B보다 작으면서 가장 큰"이라는 조건이 딱 이 패턴이다.

2.  가지치기 조건을 만드는 데 제일 오래 걸렸다.  
    "남은 자리를 전부 0으로 채운 값"이 그 가지에서 만들 수 있는 **최솟값**이라는 걸 깨닫고 나서야 풀렸다.

3.  `789 123` 처럼 아예 답이 없는 경우도 가지치기에 걸려 금방 끝난다.  
    첫 자리부터 전부 막히기 때문이다.

4.  `solve(0, '') is None` 으로 실패를 판정하는 방식은 조금 위험해 보인다.  
    성공하면 `exit()` 로 끝나니 동작은 하지만, 반환값으로 분명히 구분하는 게 나았을 것 같다.
