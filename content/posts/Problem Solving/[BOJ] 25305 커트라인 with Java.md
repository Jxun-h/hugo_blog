---
author: ["Jxun-h"]
title: "[BOJ] 25305 커트라인 with Java"
date: "2026-12-09 09:02:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25305" target="_blank">BOJ 25305 커트라인</a>

<br>

### 💡 조건

1.  N명의 응시자 중 **점수가 가장 높은 k명**이 상을 받는다.

2.  **커트라인**은 상을 받는 사람 중 점수가 가장 낮은 사람의 점수다. 그 값을 출력한다.

3.  N은 1,000 이하, k는 N 이하, 점수는 0 이상 10,000 이하이다.

4.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 2
100 76 85 93 98
```

#### 실행결과 1

```py
98
```

<br>

### ⌨️ 문제 풀이

1.  점수를 **내림차순으로 정렬**하면 앞에서 k번째가 곧 커트라인이다.
    인덱스로는 `k - 1` 번째다.

2.  자바에서는 `Collections.reverseOrder()` 를 비교자로 넘기면 내림차순이 된다.
    비교자를 직접 구현할 필요가 없다.

    ```java
    Collections.sort(arr, Collections.reverseOrder());
    System.out.println(arr.get(k-1));
    ```

3.  입력은 `Scanner` 로 받았다. N이 1,000이라 속도 걱정은 없다.
    입력이 더 컸다면 `BufferedReader` 로 바꿔야 한다.

4.  파이썬이라면 `sorted(arr, reverse=True)[k-1]` 한 줄로 같은 일을 한다.

<br>

### 🖥 소스 코드

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int k = sc.nextInt();
        ArrayList<Integer> arr = new ArrayList<>();

        for(int i=0; i<n; i++){
            arr.add(sc.nextInt());
        }

        Collections.sort(arr, Collections.reverseOrder());
        System.out.println(arr.get(k-1));
    }
}
```

<br>

### 💾 느낀점

정렬해서 k번째를 집으면 끝나는 문제라 언어를 가리지 않는다.
자바로 풀면서 `Collections.reverseOrder()` 하나로 내림차순이 되는 것을 확인했다.
