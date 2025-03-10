C 언어는 시스템 프로그래밍 및 임베디드 개발에 많이 사용되는 언어입니다. 기본적인 문법을 정리하면 다음과 같습니다.

### 1. **기본 구조**
C 프로그램은 `main()` 함수로 시작합니다. 아래는 C 프로그램의 기본 구조입니다.
```c
#include <stdio.h>  // 표준 입출력 라이브러리

int main() {
    printf("Hello, World!\n");  // 출력
    return 0;  // 프로그램 종료
}
```

### 2. **자료형**
C 언어는 다양한 자료형을 제공합니다. 주요 자료형은 다음과 같습니다.
- **정수형**: `int`, `short`, `long`, `long long`
- **실수형**: `float`, `double`, `long double`
- **문자형**: `char` (1바이트 크기)
- **기타**: `void` (반환값이 없는 함수)

### 3. **변수 선언**
변수는 사용 전에 반드시 선언해야 합니다.
```c
int age = 25;
float weight = 65.5;
char grade = 'A';
```

### 4. **연산자**
C 언어에서 사용되는 주요 연산자는 다음과 같습니다.
- **산술 연산자**: `+`, `-`, `*`, `/`, `%`
- **비교 연산자**: `==`, `!=`, `>`, `<`, `>=`, `<=`
- **논리 연산자**: `&&` (AND), `||` (OR), `!` (NOT)
- **대입 연산자**: `=`, `+=`, `-=`, `*=`, `/=`, `%=` 등
- **증감 연산자**: `++`, `--`

### 5. **조건문**
조건문은 `if`, `else`, `switch` 등을 사용하여 조건에 따른 흐름을 제어합니다.

#### `if`문
```c
if (x > 10) {
    printf("x는 10보다 큽니다.\n");
} else {
    printf("x는 10 이하입니다.\n");
}
```

#### `switch`문
```c
switch (x) {
    case 1:
        printf("x는 1입니다.\n");
        break;
    case 2:
        printf("x는 2입니다.\n");
        break;
    default:
        printf("x는 1 또는 2가 아닙니다.\n");
}
```

### 6. **반복문**
반복문은 `for`, `while`, `do-while` 등이 있습니다.

#### `for`문
```c
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}
```

#### `while`문
```c
int i = 0;
while (i < 5) {
    printf("%d\n", i);
    i++;
}
```

#### `do-while`문
```c
int i = 0;
do {
    printf("%d\n", i);
    i++;
} while (i < 5);
```

### 7. **배열**
배열은 동일한 데이터 타입을 가진 여러 개의 값을 저장하는 자료구조입니다.
```c
int arr[5] = {1, 2, 3, 4, 5};
printf("%d\n", arr[2]);  // 배열의 세 번째 요소 출력
```

### 8. **함수**
함수는 특정 작업을 수행하는 코드 블록입니다. 함수를 사용하면 코드의 재사용성을 높일 수 있습니다.
```c
int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(5, 3);
    printf("결과: %d\n", result);
    return 0;
}
```

### 9. **포인터**
포인터는 변수의 메모리 주소를 저장하는 변수입니다. 포인터를 사용하면 메모리 효율적인 프로그래밍이 가능합니다.
```c
int x = 10;
int *ptr = &x;  // ptr은 x의 주소를 저장
printf("%d\n", *ptr);  // ptr이 가리키는 값 출력 (10)
```

### 10. **구조체 (struct)**
구조체는 여러 다른 데이터 타입을 하나로 묶어서 하나의 새로운 자료형을 만드는 방법입니다.
```c
struct Person {
    char name[30];
    int age;
};

int main() {
    struct Person p1 = {"John", 25};
    printf("%s, %d\n", p1.name, p1.age);
    return 0;
}
```

### 11. **파일 입출력**
파일 입출력은 `fopen()`, `fclose()`, `fprintf()`, `fscanf()` 등을 사용하여 처리할 수 있습니다.
```c
#include <stdio.h>

int main() {
    FILE *file = fopen("test.txt", "w");  // 파일 열기
    if (file != NULL) {
        fprintf(file, "Hello, File!\n");  // 파일에 쓰기
        fclose(file);  // 파일 닫기
    }
    return 0;
}
```

### 12. **동적 메모리 할당**
`malloc()`, `calloc()`, `realloc()`, `free()`를 사용하여 동적으로 메모리를 할당하고 해제할 수 있습니다.
```c
int *ptr = (int *)malloc(sizeof(int) * 5);  // 5개의 int 크기만큼 메모리 할당
if (ptr != NULL) {
    ptr[0] = 10;
    printf("%d\n", ptr[0]);
    free(ptr);  // 할당한 메모리 해제
}
```

이 외에도 C 언어에는 많은 기능이 있지만, 위의 내용은 C 언어를 시작하는 데 있어 핵심적인 문법들을 포함한 것입니다.