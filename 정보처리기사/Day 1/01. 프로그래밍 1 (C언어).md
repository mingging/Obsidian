# 📘 Day 1 — 프로그래밍 1 (C언어)

> **목표**: C언어 코드 추적 문제를 100% 맞힌다.
> 실기에서 C언어는 매회 **2~4문제**, 배점 **10~20점**을 차지합니다.
> "코드를 읽고 출력값을 정확히 쓸 수 있느냐"가 전부입니다.

---

## 1️⃣ 변수와 자료형

### 핵심 정리

| 자료형 | 크기 (일반) | 범위 | 비고 |
|--------|------------|------|------|
| `char` | 1 byte | -128 ~ 127 | 문자 하나 또는 작은 정수 |
| `int` | 4 bytes | 약 ±21억 | 가장 많이 출제 |
| `float` | 4 bytes | 소수점 6자리 | 거의 안 나옴 |
| `double` | 8 bytes | 소수점 15자리 | 거의 안 나옴 |

> [!TIP]
> 시험에서는 `int`와 `char`만 거의 나옵니다. 소수점 자료형은 무시해도 OK!

### ✅ 변수 선언과 초기화

```c
int a = 10;       // 선언과 동시에 초기화
int b;            // 선언만 (값은 쓰레기값)
char ch = 'A';    // 문자는 작은따옴표
```

---

## 2️⃣ 연산자 — 시험에 나오는 것만!

### 산술 연산자

```c
int a = 10, b = 3;
printf("%d\n", a / b);   // 3  ← 정수끼리 나누면 소수점 버림!
printf("%d\n", a % b);   // 1  ← 나머지 연산 (★자주 출제)
```

### ⭐ 증감 연산자 (★★★ 최다 출제)

```c
int a = 5;
printf("%d\n", a++);  // 5 출력 후 a는 6이 됨 (후위)
printf("%d\n", ++a);  // 7 출력 (먼저 증가 후 출력) (전위)
```

> [!CAUTION]
> **후위(`a++`)**: 현재 값을 **먼저 사용**한 뒤 증가
> **전위(`++a`)**: **먼저 증가**한 뒤 사용
> 이것 하나만 확실히 알면 1문제는 먹고 갑니다!

### 논리/비교 연산자

```c
// 비교: ==, !=, <, >, <=, >=
// 논리: && (AND), || (OR), ! (NOT)

int x = 5;
printf("%d\n", x > 3 && x < 10);  // 1 (참)
printf("%d\n", !(x == 5));         // 0 (거짓)
```

### 비트 연산자 (가끔 출제)

| 연산자  | 의미    | 예시 (`a=5, b=3`)           | 결과         |
| ---- | ----- | ------------------------- | ---------- |
| `&`  | AND   | `5 & 3` → `0101 & 0011`   | `1` (0001) |
| `\|` | OR    | `5 \| 3` → `0101 \| 0011` | `7` (0111) |
| `^`  | XOR   | `5 ^ 3` → `0101 ^ 0011`   | `6` (0110) |
| `<<` | 좌 시프트 | `5 << 1`                  | `10` (×2)  |
| `>>` | 우 시프트 | `5 >> 1`                  | `2` (÷2)   |

---

## 3️⃣ 제어문

### if-else

```c
int score = 75;
if (score >= 90)
    printf("A");
else if (score >= 80)
    printf("B");
else if (score >= 70)
    printf("C");    // ← 이게 출력됨
else
    printf("F");
```

### switch

```c
int n = 2;
switch (n) {
    case 1: printf("one"); break;
    case 2: printf("two");          // "two" 출력
    case 3: printf("three"); break; // "three"도 출력! (fall-through)
    default: printf("other");
}
// 출력: twothree
```

> [!CAUTION]
> **`break` 없으면 다음 case로 떨어집니다!** (fall-through)
> 시험에서 `break` 빠뜨린 switch 문제가 단골로 나옵니다.

### for 반복문

```c
// 기본 구조: for(초기식; 조건식; 증감식)
for (int i = 0; i < 5; i++) {
    printf("%d ", i);
}
// 출력: 0 1 2 3 4
```

### while / do-while

```c
// while: 조건 먼저 검사
int i = 0;
while (i < 3) {
    printf("%d ", i);
    i++;
}
// 출력: 0 1 2

// do-while: 무조건 1번은 실행
int j = 10;
do {
    printf("%d ", j);
    j++;
} while (j < 3);
// 출력: 10 (조건 거짓이어도 1번 실행!)
```

---

## 4️⃣ 배열 (★★ 자주 출제)

### 1차원 배열

```c
int arr[5] = {10, 20, 30, 40, 50};

printf("%d\n", arr[0]);     // 10 (인덱스는 0부터!)
printf("%d\n", arr[4]);     // 50
printf("%d\n", sizeof(arr)); // 20 (4bytes × 5개)
```

### 2차원 배열

```c
int arr[2][3] = {{1, 2, 3}, {4, 5, 6}};

printf("%d\n", arr[0][2]);  // 3
printf("%d\n", arr[1][0]);  // 4

// 이중 for문으로 순회
for (int i = 0; i < 2; i++) {
    for (int j = 0; j < 3; j++) {
        printf("%d ", arr[i][j]);
    }
    printf("\n");
}
// 출력:
// 1 2 3
// 4 5 6
```

### 문자열 = char 배열

```c
char str[] = "Hello";
// str[0]='H', str[1]='e', ..., str[5]='\0' (널 문자!)

printf("%s\n", str);        // Hello
printf("%c\n", str[0]);     // H
printf("%d\n", strlen(str)); // 5 (널 문자 미포함)
```

---

## 5️⃣ 포인터 (★★★ 최다 출제 — 반드시 정복!)

### 핵심 개념

```
변수:  [ 값 ]  ← 데이터를 직접 저장
포인터: [ 주소 ] ← 다른 변수의 "위치"를 저장
```

```c
int a = 10;
int *p = &a;   // p는 a의 주소를 저장

printf("%d\n", a);    // 10     (a의 값)
printf("%p\n", &a);   // 0x7ff... (a의 주소)
printf("%p\n", p);    // 0x7ff... (p가 저장한 주소 = a의 주소)
printf("%d\n", *p);   // 10     (p가 가리키는 곳의 값 = a의 값)
```

> [!IMPORTANT]
> **`&` : 주소 연산자** — "이 변수의 주소를 알려줘"
> **`*` : 간접 참조(역참조) 연산자** — "이 주소에 가서 값을 읽어와"
> **`*p = 20;`** 이렇게 하면 a의 값이 20으로 바뀝니다!

### ⭐ 포인터와 배열의 관계

```c
int arr[3] = {10, 20, 30};
int *p = arr;   // 배열 이름 = 첫 번째 요소의 주소

printf("%d\n", *p);       // 10  (arr[0])
printf("%d\n", *(p+1));   // 20  (arr[1])
printf("%d\n", *(p+2));   // 30  (arr[2])

// 즉, *(p+i) == arr[i] == p[i]
```

> [!CAUTION]
> 포인터 연산 `p+1`은 "1바이트 이동"이 아닙니다!
> `int *p`일 때 `p+1`은 **4바이트(int 크기만큼)** 이동합니다.

### ⭐ 이중 포인터

```c
int a = 100;
int *p = &a;
int **pp = &p;

printf("%d\n", a);     // 100
printf("%d\n", *p);    // 100
printf("%d\n", **pp);  // 100 (pp → p → a)
```

---

## 6️⃣ 함수

### 값에 의한 호출 (Call by Value)

```c
void change(int x) {
    x = 100;  // 복사본을 바꾸는 것
}

int main() {
    int a = 10;
    change(a);
    printf("%d\n", a);  // 10 (원본 변화 없음!)
    return 0;
}
```

### 주소에 의한 호출 (Call by Reference) ★출제 포인트

```c
void change(int *x) {
    *x = 100;  // 원본의 주소로 가서 값을 바꿈
}

int main() {
    int a = 10;
    change(&a);
    printf("%d\n", a);  // 100 (원본이 바뀜!)
    return 0;
}
```

> [!IMPORTANT]
> **Call by Value** → 원본 안 바뀜
> **Call by Reference** → 원본 바뀜
> 시험에서 "함수 호출 후 값이 뭐냐" 문제는 이 차이를 묻는 겁니다!

### ⭐ 재귀 함수 (★단골 출제)

```c
int factorial(int n) {
    if (n <= 1) return 1;        // 종료 조건 (base case)
    return n * factorial(n - 1); // 자기 자신 호출
}

// factorial(5) = 5 × 4 × 3 × 2 × 1 = 120
```

#### 📝 재귀 추적 연습

```c
void func(int n) {
    if (n <= 0) return;
    printf("%d ", n);
    func(n - 1);
    printf("%d ", n);
}

int main() {
    func(3);
    return 0;
}
```

**추적:**
```
func(3): print 3 → func(2)
  func(2): print 2 → func(1)
    func(1): print 1 → func(0)
      func(0): return
    print 1
  print 2
print 3

출력: 3 2 1 1 2 3
```

---

## 7️⃣ 구조체 (가끔 출제)

```c
struct Student {
    char name[20];
    int age;
    float score;
};

int main() {
    struct Student s1 = {"Kim", 25, 95.5};
    printf("%s %d\n", s1.name, s1.age);  // Kim 25

    struct Student *p = &s1;
    printf("%s %d\n", p->name, p->age);  // Kim 25
    // 포인터로 접근할 때는 -> (화살표 연산자) 사용!
    return 0;
}
```

---

## 🔥 실전 코드 추적 연습 (5문제)

자, 이제 실전입니다! 아래 코드의 **출력값**을 직접 맞혀보세요.
답은 접어 두었으니, 먼저 풀어보고 확인하세요.

---

### 🏋️ 문제 1 — 증감 연산자

```c
#include <stdio.h>
int main() {
    int a = 5, b = 5;
    int c = a++ + ++b;
    printf("%d %d %d\n", a, b, c);
    return 0;
}
```

a = 6, b = 6, c = 11

<details>
<summary>💡 정답 보기</summary>

**출력: `6 6 11`**

| 단계 | 설명 |
|------|------|
| `a++` | 현재 a값(5)을 사용 → 이후 a=6 |
| `++b` | 먼저 b를 증가(b=6) → 6을 사용 |
| `c = 5 + 6` | c = 11 |

</details>

---

### 🏋️ 문제 2 — 반복문과 조건

```c
#include <stdio.h>
int main() {
    int sum = 0;
    for (int i = 1; i <= 10; i++) {
        if (i % 3 == 0)
            continue;
        sum += i;
    }
    printf("%d\n", sum);
    return 0;
}
```

1, 3, 7, 12, 19, 27, 37

<details>
<summary>💡 정답 보기</summary>

**출력: `37`**

3의 배수(3, 6, 9)를 **건너뜀**
`sum = 1+2+4+5+7+8+10 = 37`

</details>

---

### 🏋️ 문제 3 — 포인터

```c
#include <stdio.h>
int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int *p = arr + 2;
    printf("%d %d %d\n", *p, *(p-1), *(p+2));
    return 0;
}
```

*p = arr[0+2] = arr[2]
*p = 30
*(p-1) = arr[2-1] = arr[1] = 20
*(p+2) = arr[2+2] = arr[4] = 50

<details>
<summary>💡 정답 보기</summary>

**출력: `30 20 50`**

| 포인터 | 위치 | 값 |
|--------|------|-----|
| `p = arr+2` | arr[2] | 30 |
| `p-1` | arr[1] | 20 |
| `p+2` | arr[4] | 50 |

</details>

---

### 🏋️ 문제 4 — 함수와 포인터

```c
#include <stdio.h>
void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main() {
    int x = 3, y = 7;
    swap(&x, &y);
    printf("%d %d\n", x, y);
    return 0;
}
```

swap(3, 7)
temp = *3
*a = 7
*b = 3
x = 7, y = 3

<details>
<summary>💡 정답 보기</summary>

**출력: `7 3`**

포인터를 통해 원본 값을 직접 교환 (Call by Reference)

</details>

---

### 🏋️ 문제 5 — 재귀 함수 (★고난도)

```c
#include <stdio.h>
int func(int n) {
    if (n < 2) return n;
    return func(n-1) + func(n-2);
}

int main() {
    printf("%d\n", func(6));
    return 0;
}
```

int n = 6
1 : fun(5) + func(4) 
func(5) = func(4) + func(3) / func(4) = func(3) + func(2)
func(4) = func(3) + func(2) / func(3) = func(2) + func(1)
func(3) = func(2) + func(1) / func(2) = func(1) + func(0)


<details>
<summary>💡 정답 보기</summary>

**출력: `8`**

이것은 **피보나치 수열**입니다!
```
func(0) = 0
func(1) = 1
func(2) = 1
func(3) = 2
func(4) = 3
func(5) = 5
func(6) = 8
```

</details>

---

## 📌 Day 1 체크리스트

- [x] 증감 연산자 (전위/후위) 구분 완벽히 이해
- [x] switch의 fall-through 이해
- [x] 배열 인덱스 0부터 시작하는 것 체화
- [x] 포인터 `*`, `&` 연산자 의미 암기
- [x] 포인터와 배열의 관계 (`*(p+i) == arr[i]`) 이해
- [x] Call by Value vs Call by Reference 구분
- [ ] 재귀 함수 콜 스택 추적 가능
- [ ] 실전 문제 5개 전부 정답 맞추기

---

## 🚀 다음 단계

Day 1 학습이 끝나면 **"Day 2 시작"**이라고 말씀해 주세요!
Java의 클래스/상속/다형성과 Python 기초로 넘어갑니다.

> **궁금한 개념이 있다면 언제든 질문하세요!**
> 예: "포인터 더 자세히 알려줘", "재귀 함수 다른 예제 보여줘"
