---
author: ["Jxun-h"]
title: "[BOJ] 23795 사장님 도박은 재미로 하셔야 합니다 with Python"
date: "2026-12-18 10:28:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/23795" target="_blank">BOJ 23795 사장님 도박은 재미로 하셔야 합니다</a>

<br>

### 💡 조건

1.  윤성이가 판마다 베팅해 잃은 양의 정수가 한 줄에 하나씩 주어진다.

2.  입력의 마지막 줄에는 종료를 뜻하는 `-1` 이 들어온다.

3.  `-1` 이 나오기 전까지 잃은 돈의 총합을 출력한다.

4.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
2
3
4
5
6
7
8
9
10
-1
```

#### 실행결과 1

```py
55
```

<br>

### ⌨️ 문제 풀이

1.  누적 합 변수 `ans = 0` 을 두고 `while 1:` 로 한 줄씩 정수 `n` 을 입력받는다.

2.  `n == -1` 이면 종료 신호이므로 `break` 로 반복문을 빠져나간다.

    ```py
    while 1:
        n= int(input())
        if n == -1:
            break
        ans += n
    ```

3.  그 외의 경우에는 `ans += n` 으로 더한 뒤, 반복이 끝나면 `ans` 를 출력한다.

<br>

### 🖥 소스 코드

```py
ans = 0

while 1:
    n= int(input())
    if n == -1:
        break
    ans += n
print(ans)
```

<br>

### 💾 느낀점

종료 조건인 `-1` 이 나오기 전까지 들어오는 값을 그대로 누적하면 되는 기본 반복문 문제였다.
`-1` 을 합에 더하지 않도록 조건 확인을 `ans += n` 보다 앞에 두는 것만 챙겼다.
