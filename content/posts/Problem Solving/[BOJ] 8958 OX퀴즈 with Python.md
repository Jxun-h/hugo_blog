---
author: ["Jxun-h"]
title: "[BOJ] 8958 OX퀴즈 with Python"
date: "2026-12-09 10:22:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/8958" target="_blank">BOJ 8958 OX퀴즈</a>

<br>

### 💡 조건

1.  `O` 는 맞은 문제, `X` 는 틀린 문제다.

2.  맞은 문제의 점수는 **그 문제까지 연속된 `O` 의 개수**다.

3.  `OOXXOXXOOO` 의 점수는 1+2+0+0+1+0+0+1+2+3 = 10점이다.

4.  문자열의 길이는 80보다 작고 `O` 와 `X` 로만 이루어진다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
OOXXOXXOOO
OOXXOOXXOO
OXOXOXOXOXOXOX
OOOOOOOOOO
OOOOXOOOOXOOOOX
```

#### 실행결과 1

```py
10
9
7
55
30
```

<br>

### ⌨️ 문제 풀이

1.  "연속된 개수"는 앞에서부터 세어 나가면 그대로 구해진다.
    `cnt` 에 지금까지 이어진 `O` 의 수를 들고 다닌다.

2.  `O` 를 만나면 `cnt` 를 1 늘리고, **그 값을 그대로 점수에 더한다.**
    그 문제의 점수가 곧 그 시점의 연속 개수이기 때문이다.

    ```py
    if i == 'O':
        cnt += 1
        ans += cnt
    ```

3.  `X` 를 만나면 사슬이 끊기므로 `cnt` 를 0으로 되돌린다.
    점수는 더하지 않는다.

4.  테스트 케이스마다 `cnt` 와 `ans` 를 모두 0으로 되돌려야 한다.

5.  한 번만 훑으면 되고 따로 저장해 둘 것도 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    s = stdin.readline().rstrip()
    cnt, ans = 0, 0
    for i in s:
        if i == 'O':
            cnt += 1
            ans += cnt
        else:
            cnt = 0
    print(ans)
```

<br>

### 💾 느낀점

"그 문제까지 연속된 개수"라는 말이 곧 누적 변수라는 걸 알아채면 바로 끝나는 문제였다.
점수를 나중에 계산하지 않고 세면서 바로 더한 덕분에 반복이 한 번으로 줄었다.
