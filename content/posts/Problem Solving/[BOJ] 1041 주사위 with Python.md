---
author: ["Jxun-h"]
title: "[BOJ] 1041 주사위 with Python"
date: "2026-12-08 09:58:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1041" target="_blank">BOJ 1041 주사위</a>

<br>

### 💡 조건

1.  주사위의 여섯 면에 **A, B, C, D, E, F** 가 쓰여 있다. 전개도를 수가 밖으로 나오게 접는다.

2.  동일한 주사위 N³개를 적절히 회전시키고 쌓아서 **N × N × N 크기의 정육면체**를 만든다.

3.  이 정육면체는 탁자 위에 있으므로 **5개의 면만 보인다.**

4.  보이는 5개의 면에 쓰여 있는 **수의 합의 최솟값**을 출력한다.

5.  첫째 줄에 N이 주어지고 둘째 줄에 A, B, C, D, E, F가 차례대로 주어진다.

6.  N은 1,000,000보다 작거나 같은 자연수이고, 쓰여 있는 수는 50보다 작거나 같은 자연수이다.

7.  **그리디 알고리즘, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
1 2 3 4 5 6
```

#### 실행결과 1

```py
36
```

#### 예제 2

```py
3
1 2 3 4 5 6
```

#### 실행결과 2

```py
69
```

#### 예제 3

```py
1000000
50 50 50 50 50 50
```

#### 실행결과 3

```py
250000000000000
```

#### 예제 4

```py
10
1 1 1 1 50 1
```

#### 실행결과 4

```py
500
```

<br>

### ⌨️ 문제 풀이

1.  N이 100만이라 주사위를 하나씩 놓아 볼 수는 없다.  
    **보이는 면이 1개인 주사위, 2개인 주사위, 3개인 주사위가 각각 몇 개인지 세어** 곱하면 된다.

2.  먼저 **마주보는 면**을 알아야 한다. 전개도를 접으면 **A↔F, B↔E, C↔D** 가 서로 반대편이다.

3.  보이는 면이 1개면 그 자리에 **마주보는 두 수 중 작은 쪽**을 놓을 수 있다.  
    그래서 세 쌍의 최솟값을 모아 정렬한다.

    ```py
    sum_list.append(min(nums[0], nums[5]))
    sum_list.append(min(nums[1], nums[4]))
    sum_list.append(min(nums[2], nums[3]))
    sum_list = sorted(sum_list)
    ```

4.  보이는 면이 2개면 **서로 마주보지 않는 두 면**이므로 서로 다른 쌍에서 하나씩 골라야 한다.  
    그래서 정렬한 값의 앞 두 개를 더한 것이 최소다.

5.  3개도 같은 이유로 세 쌍에서 하나씩, 즉 세 값을 모두 더한 것이 최소다.

    ```py
    min1 = sum_list[0]
    min2 = sum_list[0] + sum_list[1]
    min3 = sum_list[0] + sum_list[1] + sum_list[2]
    ```

6.  이제 개수를 센다. **3면이 보이는 주사위는 윗면의 네 모서리** 4개뿐이다.

7.  **2면이 보이는 주사위**는 윗면 테두리의 나머지 `4 × (n-2)` 개와 옆면 세로 모서리 `4 × (n-1)` 개다.

8.  나머지가 전부 1면이다. 윗면 안쪽 `(n-2)²` 와 옆면 안쪽 `4 × (n-1) × (n-2)` 를 더한다.

    ```py
    n1 = (n - 2) * (n - 2) + 4 * (n - 1) * (n - 2)
    n2 = 4 * (n - 2) + 4 * (n - 1)
    n3 = 4
    ```

9.  **N이 1이면 예외다.** 주사위 하나에서 5면이 보이므로 가장 큰 면 하나를 바닥으로 내리면 된다.  
    여섯 수를 정렬해 작은 다섯 개를 더한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
nums = list(map(int, stdin.readline().rstrip("\n").split()))

sum_val = 0

sum_list = []

if n == 1:
    nums = sorted(nums)
    for i in range(0, 5):
        sum_val += nums[i]
else:
    sum_list.append(min(nums[0], nums[5]))
    sum_list.append(min(nums[1], nums[4]))
    sum_list.append(min(nums[2], nums[3]))
    sum_list = sorted(sum_list)

    min1 = sum_list[0]
    min2 = sum_list[0] + sum_list[1]
    min3 = sum_list[0] + sum_list[1] + sum_list[2]

    n1 = (n - 2) * (n - 2) + 4 * (n - 1) * (n - 2)
    n2 = 4 * (n - 2) + 4 * (n - 1)
    n3 = 4

    sum_val += n1 * min1
    sum_val += n2 * min2
    sum_val += n3 * min3

print(sum_val)
```

<br>

### 💾 느낀점

1.  **개수를 세는 문제**였다. 탐색이 아니라 종이에 정육면체를 그려 가며 세는 쪽이 빨랐다.

2.  마주보는 면을 전개도에서 읽어 내는 게 첫 관문이었다.  
    E-A-B-F 가 한 띠를 이루므로 A↔F, B↔E 가 반대편이라는 걸 접어 보고 확인했다.

3.  2면이 보이는 자리는 **반드시 서로 마주보지 않는 두 면**이라는 점이 중요했다.  
    그래서 같은 쌍에서 둘을 고를 수 없고, 정렬한 뒤 앞에서부터 더하면 된다.

4.  N=1 만 따로 빼야 한다는 걸 놓치면 공식에서 `(n-2)` 가 음수가 되어 엉뚱한 값이 나온다.  
    경계 하나를 분리하는 게 공식 문제에서는 거의 필수인 것 같다.
