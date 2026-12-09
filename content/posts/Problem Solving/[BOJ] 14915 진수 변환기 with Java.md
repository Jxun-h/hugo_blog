---
author: ["Jxun-h"]
title: "[BOJ] 14915 진수 변환기 with Java"
date: "2026-12-09 10:35:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14915" target="_blank">BOJ 14915 진수 변환기</a>

<br>

### 💡 조건

1.  정수 m과 n을 입력받아 **10진수 m을 n진수로** 바꿔 출력한다.

2.  11진수 이상에서 10 이상의 자리는 `A`~`F` 로 쓴다.

3.  0 ≤ m ≤ 1,000,000 이고 2 ≤ n ≤ 16 이다.

4.  **문자열, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8 2
```

#### 실행결과 1

```py
1000
```

#### 예제 2

```py
15 4
```

#### 실행결과 2

```py
33
```

#### 예제 3

```py
248 16
```

#### 실행결과 3

```py
F8
```

<br>

### ⌨️ 문제 풀이

1.  나눗셈을 반복해 나머지를 모으는 방식으로 직접 구현할 수도 있지만,
    자바의 `Integer.toString` 은 **진법을 두 번째 인자로** 받는다.

    ```java
    String temp = Integer.toString(n, m);
    ```

2.  여기서 `n` 이 바꿀 수, `m` 이 진법이다.
    한 줄로 변환이 끝나므로 자릿수를 모아 뒤집는 과정이 필요 없다.

3.  다만 이 함수는 10 이상의 자리를 **소문자** `a`~`f` 로 돌려준다.
    문제는 대문자를 요구하므로 `toUpperCase()` 를 한 번 더 건다.

    ```java
    System.out.println(temp.toUpperCase());
    ```

4.  2진법부터 16진법까지 모두 같은 함수로 처리되므로 분기가 필요 없다.

5.  `Scanner` 로 두 정수를 차례로 읽으면 공백 구분은 알아서 처리된다.

<br>

### 🖥 소스 코드

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int m = sc.nextInt();
        String temp = Integer.toString(n, m);
        System.out.println(temp.toUpperCase());
    }
}
```

<br>

### 💾 느낀점

진법 변환은 직접 만들어 본 적이 있어서 익숙했는데, 표준 라이브러리에 이미 들어 있다는 걸 알고 나니 할 일이 두 줄로 줄었다.
대신 결과가 소문자로 나온다는 세부를 모르면 틀리게 되는데, 그런 부분은 결국 예제를 돌려 봐야 알 수 있었다.
