# 🔄 재귀 함수 (Recursive Function) 심화

> **Day 1 보충 자료** — [[Day 1 - 프로그래밍 1 (C언어)]] 에서 이어집니다.
> 재귀 함수는 정보처리기사 실기에서 **거의 매회 출제**됩니다.
> 코드를 보고 출력값을 정확히 쓸 수 있어야 합니다.

---

## 1️⃣ 재귀 함수란?

**자기 자신을 호출하는 함수**입니다.

```c
void func(int n) {
    if (n == 0) return;  // ① 종료 조건 (Base Case)
    func(n - 1);         // ② 자기 자신 호출 (Recursive Case)
}
```

> [!IMPORTANT]
> 재귀 함수에는 반드시 **두 가지**가 있어야 합니다:
> 1. **종료 조건 (Base Case)** — 없으면 무한 반복 → 스택 오버플로우!
> 2. **재귀 호출 (Recursive Case)** — 문제를 점점 작게 만들면서 자기 자신 호출

---

## 2️⃣ 콜 스택(Call Stack) 이해하기

재귀를 추적하려면 **콜 스택**을 이해해야 합니다.
함수가 호출될 때마다 스택에 **쌓이고**, `return`하면 **위에서부터 꺼냅니다**.

```
func(3) 호출
├── func(2) 호출
│   ├── func(1) 호출
│   │   ├── func(0) 호출 → return (종료 조건)
│   │   └── func(1) 나머지 코드 실행 → return
│   └── func(2) 나머지 코드 실행 → return
└── func(3) 나머지 코드 실행 → return
```

> [!TIP]
> **핵심**: 재귀 호출 **아래에 있는 코드**는 호출이 돌아온 **후에** 실행됩니다!
> 이것만 기억하면 대부분의 재귀 문제를 풀 수 있습니다.

---

## 3️⃣ 재귀 출제 패턴 3가지

### 패턴 A: 호출 전에 출력 (내려가면서 출력)

```c
void func(int n) {
    if (n == 0) return;
    printf("%d ", n);    // ← 호출 "전"에 출력
    func(n - 1);
}
// func(4) 출력: 4 3 2 1
```

**추적:**
```
func(4): print 4 → func(3)
func(3): print 3 → func(2)
func(2): print 2 → func(1)
func(1): print 1 → func(0)
func(0): return
```

### 패턴 B: 호출 후에 출력 (올라오면서 출력) ★자주 출제

```c
void func(int n) {
    if (n == 0) return;
    func(n - 1);
    printf("%d ", n);    // ← 호출 "후"에 출력
}
// func(4) 출력: 1 2 3 4
```

**추적:**
```
func(4): func(3) 호출 → (돌아온 후) print 4
  func(3): func(2) 호출 → (돌아온 후) print 3
    func(2): func(1) 호출 → (돌아온 후) print 2
      func(1): func(0) 호출 → (돌아온 후) print 1
        func(0): return
      print 1  ← 여기서부터 역순으로 출력!
    print 2
  print 3
print 4
```

> [!CAUTION]
> **패턴 A**는 `4 3 2 1` (큰 수부터)
> **패턴 B**는 `1 2 3 4` (작은 수부터)
> `printf`가 재귀 호출 **위**냐 **아래**냐에 따라 출력 순서가 뒤집힙니다!

### 패턴 C: 호출 전후 모두 출력 (★★★ 가장 자주 출제)

```c
void func(int n) {
    if (n == 0) return;
    printf("%d ", n);    // ← 내려가면서 출력
    func(n - 1);
    printf("%d ", n);    // ← 올라오면서 출력
}
// func(3) 출력: 3 2 1 1 2 3
```

**추적 (들여쓰기로 깊이 표현):**
```
func(3): print 3
  func(2): print 2
    func(1): print 1
      func(0): return
    print 1          ← func(1)로 돌아옴
  print 2            ← func(2)로 돌아옴
print 3              ← func(3)으로 돌아옴

출력: 3 2 1 1 2 3
```

---

## 4️⃣ 재귀로 값 계산하기 (return형 재귀)

### 팩토리얼

```c
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}
```

**추적 (안에서 바깥으로 풀기):**
```
factorial(5)
= 5 * factorial(4)
= 5 * 4 * factorial(3)
= 5 * 4 * 3 * factorial(2)
= 5 * 4 * 3 * 2 * factorial(1)
= 5 * 4 * 3 * 2 * 1
= 120
```

### ⭐ 피보나치 수열 (★★★ 최다 출제)

```c
int fibo(int n) {
    if (n < 2) return n;
    return fibo(n-1) + fibo(n-2);
}
```

> [!TIP]
> **피보나치 추적 꿀팁**: 복잡하게 펼치지 말고 **아래에서 위로** 쌓아 올리세요!

```
fibo(0) = 0  ← Base Case
fibo(1) = 1  ← Base Case
fibo(2) = fibo(1) + fibo(0) = 1 + 0 = 1
fibo(3) = fibo(2) + fibo(1) = 1 + 1 = 2
fibo(4) = fibo(3) + fibo(2) = 2 + 1 = 3
fibo(5) = fibo(4) + fibo(3) = 3 + 2 = 5
fibo(6) = fibo(5) + fibo(4) = 5 + 3 = 8  ✅
```

이렇게 **표로 정리**하면 절대 안 틀립니다:

| n | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| fibo(n) | 0 | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 |

> [!IMPORTANT]
> 시험장에서 피보나치가 나오면:
> 1. `fibo(0)=0`, `fibo(1)=1` 적고
> 2. 아래에서 위로 **더해 올라가기**
> 3. 위에서 아래로 펼치면 실수하기 쉬움!

---

## 5️⃣ 실전 코드 추적 연습 (5문제)

직접 풀어보세요! 답은 접어 두었습니다.

---

### 🏋️ 문제 1 — 기본 재귀

```c
#include <stdio.h>
void func(int n) {
    if (n <= 0) return;
    func(n - 2);
    printf("%d ", n);
}

int main() {
    func(5);
    return 0;
}
```

func(5) = func(3) 
1 3 5

<details>
<summary>💡 정답 보기</summary>

**출력: `1 3 5`**

```
func(5) → func(3) → func(1) → func(-1): return
print 1
print 3
print 5
```

호출 **후**에 출력이므로 작은 수부터 출력!
n이 2씩 줄어들므로 홀수만 출력됩니다.

</details>

---

### 🏋️ 문제 2 — 전후 출력 재귀

```c
#include <stdio.h>
void func(int n) {
    if (n > 3) return;
    printf("%d ", n);
    func(n + 1);
    printf("%d ", n);
}

int main() {
    func(1);
    return 0;
}
```
1 
<details>
<summary>💡 정답 보기</summary>

**출력: `1 2 3 3 2 1`**

```
func(1): print 1
  func(2): print 2
    func(3): print 3
      func(4): return (n > 3)
    print 3
  print 2
print 1
```

이번에는 n이 **증가**하는 재귀입니다! 패턴 C와 동일합니다.

</details>

---

### 🏋️ 문제 3 — return형 재귀 계산

```c
#include <stdio.h>
int func(int n) {
    if (n == 1) return 1;
    if (n % 2 == 0)
        return n + func(n - 1);
    else
        return n * func(n - 1);
}

int main() {
    printf("%d\n", func(5));
    return 0;
}
```

<details>
<summary>💡 정답 보기</summary>

**출력: `39`**

```
func(5) = 5 * func(4)           // 5는 홀수 → 곱하기
func(4) = 4 + func(3)           // 4는 짝수 → 더하기
func(3) = 3 * func(2)           // 3은 홀수 → 곱하기
func(2) = 2 + func(1)           // 2는 짝수 → 더하기
func(1) = 1                     // Base Case

역추적:
func(2) = 2 + 1 = 3
func(3) = 3 * 3 = 9
func(4) = 4 + 9 = 13
func(5) = 5 * 13 = 65
```

🔴 **정정: 답은 65입니다!**

아... 아닙니다, 차근차근 다시:
```
func(1) = 1
func(2) = 2 + func(1) = 2 + 1 = 3
func(3) = 3 * func(2) = 3 * 3 = 9
func(4) = 4 + func(3) = 4 + 9 = 13
func(5) = 5 * func(4) = 5 * 13 = 65
```

**정답: `65`**

</details>

---

### 🏋️ 문제 4 — 배열과 재귀

```c
#include <stdio.h>
int arr[5] = {2, 8, 1, 5, 3};

int func(int n) {
    if (n == 0) return arr[0];
    int prev = func(n - 1);
    if (arr[n] > prev)
        return arr[n];
    else
        return prev;
}

int main() {
    printf("%d\n", func(4));
    return 0;
}
```

<details>
<summary>💡 정답 보기</summary>

**출력: `8`**

이 함수는 배열에서 **최댓값**을 찾는 재귀입니다!

```
func(4): prev = func(3), arr[4]=3
  func(3): prev = func(2), arr[3]=5
    func(2): prev = func(1), arr[2]=1
      func(1): prev = func(0), arr[1]=8
        func(0): return arr[0] = 2
      prev=2, arr[1]=8, 8>2 → return 8
    prev=8, arr[2]=1, 1<8 → return 8
  prev=8, arr[3]=5, 5<8 → return 8
prev=8, arr[4]=3, 3<8 → return 8
```

</details>

---

### 🏋️ 문제 5 — 자릿수 분해 재귀 (★고난도)

```c
#include <stdio.h>
void func(int n) {
    if (n == 0) return;
    func(n / 10);
    printf("%d ", n % 10);
}

int main() {
    func(2025);
    return 0;
}
```

<details>
<summary>💡 정답 보기</summary>

**출력: `2 0 2 5`**

```
func(2025) → func(202) → func(20) → func(2) → func(0): return
print 2%10 = 2
print 20%10 = 0
print 202%10 = 2
print 2025%10 = 5
```

이 함수는 정수의 **각 자릿수를 순서대로 출력**합니다!
`n/10`으로 맨 앞 자릿수까지 내려간 후, 올라오면서 `n%10`으로 한 자리씩 출력.

> 만약 `printf`가 재귀 호출 **위**에 있었다면?
> → `5 2 0 2` (역순 출력!)

</details>

---

## 6️⃣ 재귀 추적 필살기 정리

### ✏️ 시험장 추적법

```
1단계: 종료 조건(Base Case)이 뭔지 확인
2단계: 재귀 호출 방향 파악 (n이 줄어드는지 늘어나는지)
3단계: printf가 호출 전(위)인지 후(아래)인지 확인
4단계: 들여쓰기로 콜 스택 그리기
5단계: return할 때 아래 코드 실행되는 것 잊지 말기
```

### 📌 외워야 할 체크리스트

| 유형 | 출력 위치 | 결과 순서 |
|------|----------|----------|
| 호출 전 출력 | `printf` → `func()` | 큰 → 작 (내림차순) |
| 호출 후 출력 | `func()` → `printf` | 작 → 큰 (오름차순) |
| 전후 모두 출력 | `printf` → `func()` → `printf` | 대칭 (팰린드롬) |

---

## 🚀 다음 단계

재귀가 충분히 이해됐다면 **Day 1 학습 완료**입니다!
**"Day 2 시작"**이라고 말씀해 주세요 — Java/Python으로 넘어갑니다.

> 아직 헷갈리는 부분이 있다면 질문해 주세요!
> 예: "콜 스택을 그림으로 더 보여줘", "피보나치 다른 변형 문제 줘"
