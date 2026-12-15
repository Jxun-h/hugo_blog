---
author: ["Jxun-h"]
title: "[BOJ] 4388 받아올림 with Python"
date: "2026-12-15 18:18:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4388" target="_blank">BOJ 4388 받아올림</a>

<br>

### 💡 조건

1.  두 수를 더할 때 **받아올림이 몇 번** 일어나는지 구한다.

2.  받아올림은 한 자리를 더한 값이 두 자리가 되어 1을 왼쪽으로 올려 주는 것이다.

3.  각 수는 10자리 이내이고, 마지막 줄에는 **0 0** 이 주어진다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
123 456
555 555
123 594
0 0
```

#### 실행결과 1

```py
0
3
1
```

<br>

### ⌨️ 문제 풀이

1.  받아올림은 **오른쪽 자리부터** 생기므로 두 수를 뒤집어 놓고 앞에서부터 본다.

    ```py
    a_ = list(reversed(a))
    b_ = list(reversed(b))
    ```

2.  같은 자리끼리 더해 10 이상이면 받아올림을 한 번 세고,
    **왼쪽 자리에 1을 더해 둔다.** 그래야 다음 자리에서 그 1이 반영된다.

    ```py
    if int(a_[x]) + int(b_[x]) >= 10:
        result += 1
        a_[x + 1] = str(int(a_[x]) + 1)
    ```

3.  자릿수가 다르면 짧은 쪽이 먼저 끝난다. 그 뒤로는 **올라온 1 때문에 10이 된 자리**만 확인하면 된다.
    그런 자리가 없으면 더 이상 받아올림이 생기지 않으므로 멈춘다.

4.  제출한 코드는 긴 쪽을 기준으로 돌면서 짧은 쪽의 인덱스가 없을 때를 `try`/`except` 로 받았다.
    길이를 맞춰 **짧은 쪽 앞에 0을 채워 두면** 분기 없이 한 번의 반복으로 끝난다.

5.  `0 0` 을 만나면 멈춘다. 이 줄은 출력하지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


while 1:
    result = 0

    a, b = stdin.readline().rstrip().split()

    if int(a) == 0 and int(b) == 0:
        break

    else:
        a_ = list(reversed(a))
        b_ = list(reversed(b))

        if len(a_) >= len(b_):
            for x in range(len(a_)):
                try:
                    i = a_[x]
                    k = b_[x]

                    if int(a_[x]) + int(b_[x]) >= 10:
                        result += 1
                        try:
                            a_[x + 1] = str(int(a_[x]) + 1)
                        except:
                            pass
                    else:
                        continue
                except:
                    i = a_[x]

                    if int(a_[x]) >= 10:
                        result += 1
                        try:
                            a_[x + 1] = str(int(a_[x]) + 1)
                        except:
                            pass
                    else:
                        break
        else:
            for x in range(len(b_)):
                try:
                    i = b_[x]
                    k = a_[x]

                    if int(a_[x]) + int(b_[x]) >= 10:
                        result += 1
                        try:
                            b_[x + 1] = str(int(b_[x]) + 1)
                        except:
                            pass

                    else:
                        continue

                except:
                    i = b_[x]

                    if int(b_[x]) >= 10:
                        result += 1
                        try:
                            b_[x + 1] = str(int(b_[x]) + 1)
                        except:
                            pass
                    else:
                        break

        print(result)
```

<br>

### 💾 느낀점

받아올림을 세는 문제라 더한 결과 자체는 필요 없고, 자리마다 넘침이 있었는지만 보면 됐다.
길이가 다른 두 수를 다루는 부분을 예외 처리로 막아 두었는데, 0을 채워 길이를 맞추는 쪽이 훨씬 읽기 좋았을 것 같다.
