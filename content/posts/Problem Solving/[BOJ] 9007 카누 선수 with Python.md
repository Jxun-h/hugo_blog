---
author: ["Jxun-h"]
title: "[BOJ] 9007 카누 선수 with Python"
date: "2026-12-08 09:42:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "투 포인터", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9007" target="_blank">BOJ 9007 카누 선수</a>

<br>

### 💡 조건

1.  KSS의 네 반에서 **각 반마다 한 명씩** 뽑아 카누 선수 네 명을 정한다.

2.  네 명의 몸무게 합이 보트의 특정 값 **k에 가장 가까운** 조합을 찾는다.

3.  첫 줄에 테스트 케이스의 개수 T가 주어진다. 각 테스트 케이스에 k(1 ≤ k ≤ 40,000,000)와 반의 학생 수 n(1 ≤ n ≤ 1,000)이 주어진다.

4.  이어지는 4개의 줄에 각 반 학생들의 몸무게가 n개씩 주어진다. 몸무게는 1에서 10,000,000 사이다.

5.  카누 선수로 지목된 학생들의 **몸무게의 총합**을 출력한다.

6.  **이분 탐색, 투 포인터, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
300 4
60 52 80 40
75 68 88 63
48 93 48 54
56 73 49 75
8 3
1 2 3
1 2 3
1 2 3
1 2 3
32 2
2 5
9 4
10 20
4 2
```

#### 실행결과 1

```py
301
8
31
```

<br>

### ⌨️ 문제 풀이

1.  네 반에서 하나씩 고르면 경우의 수가 n⁴ = 10¹² 이다. 그대로는 안 된다.

2.  그래서 **두 반씩 묶는다.** 1·2반의 합을 모두 만들어 `f` 에, 3·4반의 합을 `s` 에 담으면 각각 n² = 100만 개다.

    ```py
    for i in range(n):
        for j in range(n):
            data = arr[0][i] + arr[1][j]
            f.append(data)
    ```

3.  이제 `f` 에서 하나, `s` 에서 하나를 골라 합이 k에 가장 가까운 쌍을 찾는 문제가 된다.

4.  두 배열을 **정렬한 뒤 양 끝에서 좁혀 오는 투 포인터**를 쓴다.  
    `l` 은 `f` 의 왼쪽, `r` 은 `s` 의 오른쪽에서 시작한다.

5.  합이 k보다 크면 `r` 을 당기고, 작으면 `l` 을 밀고, 같으면 바로 끝낸다.

    ```py
    if f[l] + s[r] > k:
        r -= 1
    elif f[l] + s[r] < k:
        l += 1
    else:
        break
    ```

6.  움직이기 전에 **지금 합이 더 가까운지** 확인해 `ans` 를 갱신한다.

7.  차이가 같으면 **더 작은 합**을 고른다. 문제의 요구 사항이다.

    ```py
    elif temp_diff == diff:
        ans = min(ans, f[l] + s[r])
    ```

8.  n이 1,000이면 중간 배열이 100만 개씩이라 정렬이 두 번 들어간다. 그게 이 풀이의 주 비용이다.

9.  n⁴ 을 n² log n 으로 줄이는 **중간에서 만나기** 기법이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


for tc in range(int(stdin.readline())):
    k, n = map(int, stdin.readline().split())
    arr = [list(map(int, stdin.readline().split())) for _ in range(4)]
    f, s = [], []
    for i in range(n):
        for j in range(n):
            data = arr[0][i] + arr[1][j]
            f.append(data)

    for i in range(n):
        for j in range(n):
            data = arr[2][i] + arr[3][j]
            s.append(data)

    f.sort()
    s.sort()
    l, r = 0, len(s) - 1
    ans, diff = int(1e9), int(1e9)

    while l < len(f) and r >= 0:
        temp_diff = abs(f[l] + s[r] - k)
        if temp_diff < diff:
            diff = temp_diff
            ans = f[l] + s[r]

        elif temp_diff == diff:
            ans = min(ans, f[l] + s[r])

        if f[l] + s[r] > k:
            r -= 1

        elif f[l] + s[r] < k:
            l += 1

        else:
            break

    if l < len(f) and r >= 0:
        temp_diff = abs(f[l] + s[r] - k)
        if temp_diff < diff:
            diff = abs(f[l] - s[r] - k)
            ans = f[l] + s[r]

    print(ans)
```

<br>

### 💾 느낀점

1.  **n⁴ 을 두 덩어리로 쪼개 n² 두 개로 바꾸는** 중간에서 만나기를 제대로 써 본 문제였다.  
    네 개를 둘씩 묶는다는 발상 하나로 규모가 완전히 달라진다.

2.  묶은 뒤에는 "두 배열에서 하나씩 골라 합이 k에 가까운 쌍"이라 두 용액 문제와 똑같아졌다.  
    익숙한 모양으로 바꾸는 게 결국 핵심이었다.

3.  동점일 때 작은 값을 고르라는 조건을 놓치면 틀린다.  
    절댓값만 비교하면 걸러지지 않는다.

4.  100만 개짜리 리스트 두 개를 만들고 정렬하는 비용이 꽤 커서 테스트 케이스가 많으면 빠듯했다.
