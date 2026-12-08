---
author: ["Jxun-h"]
title: "[BOJ] 18114 블랙 프라이데이 with Python"
date: "2026-12-08 09:54:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "투 포인터", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18114" target="_blank">BOJ 18114 블랙 프라이데이</a>

<br>

### 💡 조건

1.  백화점에서 제시하는 양의 정수 무게 **C에 딱 맞게** 물건들을 가져오면 전부 만 원에 판매한다.

2.  선택할 수 있는 물건은 **최대 3개**까지이고 **같은 물건을 중복 선택할 수 없다.**

3.  백화점에서 판매하는 **물건들의 무게는 모두 다르다.**

4.  첫 번째 줄에 물건의 개수 N과 제시하는 무게 C가 주어진다. (1 ≤ N ≤ 5,000, 1 ≤ C ≤ 10⁸)

5.  다음 줄에 N개 물건의 무게 w가 주어진다. (1 ≤ w ≤ 10⁸)

6.  조건을 만족하는 조합이 있으면 **1**, 없으면 **0** 을 출력한다.

7.  **이분 탐색, 투 포인터 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 5
1 2 3 4 5
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
3 13
3 7 8
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  고르는 개수가 **1개, 2개, 3개** 세 가지다. 각각을 확인하면 된다.

2.  1개는 **C라는 무게의 물건이 있는지**만 보면 된다.

3.  2개와 3개는 **두 개를 고정하고 나머지 하나를 찾는** 방식으로 한 번에 처리한다.

4.  "그 무게의 물건이 있는지"를 빠르게 보려고 **무게를 인덱스로 쓰는 배열**을 만든다.

    ```py
    arr = [0 for _ in range(10 ** 8 + 1)]
    for k in range(n):
        arr[prices[k]] = 1
    ```

5.  무게가 10⁸ 까지라 배열이 1억 칸이다. 메모리를 많이 쓰지만 **조회가 O(1)** 이라 단순하다.

6.  두 물건을 고르는 이중 반복을 돌면서 **합이 정확히 C면** 2개짜리 조합이 된다.

    ```py
    if prices[k] + prices[j] == c:
        tf = True
        break
    ```

7.  합이 C보다 작으면 **남은 무게 `temp` 의 물건이 있는지** 본다. 있으면 3개짜리 조합이다.

    ```py
    temp = c - (prices[k] + prices[j])
    if arr[temp] and temp != prices[k] and temp != prices[j]:
    ```

8.  **무게가 모두 다르다**는 조건 덕분에 `temp` 가 앞의 두 무게와 다르기만 하면 서로 다른 물건이 보장된다.

9.  N이 5,000이라 이중 반복이 1,250만 번이다. 하나라도 찾으면 바로 끊는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, c = map(int, stdin.readline().split())
prices = list(map(int, stdin.readline().split()))
tf = False
arr = [0 for _ in range(10 ** 8 + 1)]

for k in range(n):
    arr[prices[k]] = 1

if arr[c]:
    tf = True
    
else:
    for k in range(n):
        for j in range(k + 1, n):
            if prices[k] + prices[j] == c:
                tf = True
                break

            elif prices[k] + prices[j] < c:
                temp = c - (prices[k] + prices[j])
                if arr[temp] and temp != prices[k] and temp != prices[j]:
                    tf = True
                    break

        if tf:
            break

print(1 if tf else 0)
```

<br>

### 💾 느낀점

1.  **세 수의 합**을 묻는 문제인데, 무게 범위가 작아서 **배열 조회**로 세 번째를 바로 찾을 수 있었다.  
    정렬 후 투 포인터를 쓰는 방법보다 생각할 게 적었다.

2.  1억 칸짜리 리스트를 잡는 건 과감한 선택이었다.  
    실제로 재 보니 760MB 가까이 쓴다. 메모리 제한이 넉넉한 문제라 통과했다.

3.  무게가 모두 다르다는 조건이 없었으면 `temp != prices[k]` 같은 값 비교로는 부족했을 것이다.  
    인덱스 기준으로 세어야 했다.

4.  최대 3개라는 상한 덕분에 "두 개 고정 + 하나 조회"로 끝났다.  
    개수가 늘었으면 전혀 다른 접근이 필요했을 것 같다.
