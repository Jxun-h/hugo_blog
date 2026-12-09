---
author: ["Jxun-h"]
title: "[BOJ] 3062 수 뒤집기 with Java"
date: "2026-12-09 10:14:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3062" target="_blank">BOJ 3062 수 뒤집기</a>

<br>

### 💡 조건

1.  수 N과 **N을 뒤집은 수**를 더한다.

2.  그 합이 **좌우 대칭**이면 `YES`, 아니면 `NO` 를 출력한다.

3.  테스트 케이스는 T개이고 N은 10 이상 100000 이하다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
13
58
120
5056
```

#### 실행결과 1

```py
YES
NO
YES
NO
```

<br>

### ⌨️ 문제 풀이

1.  뒤집기와 대칭 판별이 전부라 **문자열로 다루는 것**이 편하다.
    자바에서는 `StringBuffer` 에 `reverse()` 가 있어 그대로 쓸 수 있다.

2.  입력을 받아 원래 문자열과 뒤집은 문자열을 각각 들고 있는다.

    ```java
    StringBuffer s = new StringBuffer(sc.next());
    String temp1 = s.toString();
    String temp2 = s.reverse().toString();
    ```

3.  `reverse()` 는 **원본을 바꾼다.**
    그래서 뒤집기 전에 `temp1` 로 원래 모습을 먼저 복사해 둔 것이다.

4.  두 문자열을 정수로 바꿔 더하고, 그 결과를 다시 문자열로 만든다.

    ```java
    String res1 = Integer.toString(Integer.parseInt(temp1) + Integer.parseInt(temp2));
    ```

5.  합이 대칭인지는 **뒤집은 것과 같은지**로 확인한다.
    여기서도 `StringBuffer` 를 하나 더 만들어 뒤집고 `equals` 로 비교한다.

6.  N이 100000 이하라 합이 정수 범위를 넘지 않는다.

<br>

### 🖥 소스 코드

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        for(int i=0; i<n; i++){
            StringBuffer s = new StringBuffer(sc.next());
            String temp1 = s.toString();
            String temp2 = s.reverse().toString();
            String res1 = Integer.toString(Integer.parseInt(temp1) + Integer.parseInt(temp2));
            StringBuffer res2 = new StringBuffer(res1);
            if(res1.equals(res2.reverse().toString())) System.out.println("YES");
            else System.out.println("NO");
        }
    }
}
```

<br>

### 💾 느낀점

파이썬이라면 슬라이싱 한 번으로 끝날 뒤집기를, 자바에서는 `StringBuffer` 를 거쳐야 했다.
`reverse()` 가 새 객체를 돌려주는 게 아니라 원본을 바꾼다는 점만 조심하면 흐름은 똑같았다.
