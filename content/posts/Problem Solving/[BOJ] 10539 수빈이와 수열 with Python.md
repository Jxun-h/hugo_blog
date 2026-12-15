---
author: ["Jxun-h"]
title: "[BOJ] 10539 수빈이와 수열 with Python"
date: "2026-12-15 19:05:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10539" target="_blank">BOJ 10539 수빈이와 수열</a>

<br>

### 💡 조건

1.  수열 A의 **첫 항부터 k번째 항까지의 평균**이 수열 B의 k번째 항이다.

2.  **B가 주어질 때 A를 복원**해 출력한다.

3.  N은 100 이하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
2
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
4
3 2 3 5
```

#### 실행결과 2

```py
3 1 5 11
```

#### 예제 3

```py
5
1 2 2 3 4
```

#### 실행결과 3

```py
1 3 2 6 8
```

<br>

### ⌨️ 문제 풀이

1.  B의 정의를 뒤집으면 된다.
    `B_k × k` 는 A의 1번부터 k번까지의 **합**이다.

2.  그 합에서 **이미 구한 A의 앞부분 합**을 빼면 A의 k번째 항이 나온다.

    ```py
    result.append(arr[step-1] * step - sum(result[:step]))
    ```

3.  첫 항은 `B_1` 과 같으므로 그대로 넣고 시작한다.

4.  앞에서부터 하나씩 구해 나가기 때문에 **이전 결과가 필요**하다.
    누적 합을 변수로 들고 다니면 `sum` 을 매번 부르지 않아도 된다.

5.  N이 1인 경우는 입력이 한 줄로 끝나므로 따로 처리했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())


if n == 1:
    print(int(stdin.readline().rstrip()))

else:
    arr = list(map(int, stdin.readline().rstrip().split()))
    result = [arr[0]]
    for step in range(2, n+1):
        result.append(arr[step-1] * step - sum(result[:step]))
    print(' '.join(map(str, result)))
```

<br>

### 💾 느낀점

평균을 합으로 되돌리는 순간 문제가 단순한 뺄셈으로 바뀌었다.
"앞까지의 합"을 알고 있으면 다음 항이 바로 나오는 구조라, 순서대로 구해 가는 것이 자연스러웠다.
