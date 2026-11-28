
# C++ Stack 구현 및 예외 처리

## 1. 동적 배열 기반 Stack

- topIndex: 현재 원소 개수 및 다음 삽입 위치
- arraySize: 현재 할당된 배열 용량
- 마지막 원소: dataArray[topIndex - 1]
- pop()은 데이터를 지우지 않고 인덱스만 감소
- 빈 상태에서 unsigned 감소 시 Underflow 발생

```cpp
#include <cstring>

class Stack
{
private:
    unsigned int topIndex = 0;
    unsigned int arraySize = 32;
    int* dataArray = new int[arraySize];

public:
    Stack() = default;
    Stack(const Stack&) = delete;
    Stack& operator=(const Stack&) = delete;

    void push(int data)
    {
        if (topIndex == arraySize)
        {
            unsigned int newSize = arraySize * 2;
            int* newArray = new int[newSize];

            std::memcpy(newArray, dataArray,
                        topIndex * sizeof(int));

            delete[] dataArray;
            dataArray = newArray;
            arraySize = newSize;
        }

        dataArray[topIndex++] = data;
    }

    bool pop()
    {
        if (topIndex == 0) return false;
        topIndex--;
        return true;
    }

    bool tryTop(int& result) const
    {
        if (topIndex == 0) return false;
        result = dataArray[topIndex - 1];
        return true;
    }

    ~Stack()
    {
        delete[] dataArray;
    }
};
```

## 2. 동적 배열 확장 원리

vector도 동일한 원리를 사용한다.

1. 더 큰 배열 할당
2. 기존 데이터 복사
3. 기존 배열 해제
4. 포인터 교체
5. 용량 갱신

- 1개씩 확장: 삽입 N회 수행 시 O(N²)
- 2배씩 확장: 삽입 N회 수행 시 O(N)
- push: 분할상환 O(1), 최악 O(N)
- pop, top: O(1)

## 3. 메모리 관리 주의사항

- new → delete
- new[] → delete[]
- memcpy의 시간복잡도: O(N)
- memcpy 크기는 원소 개수 * sizeof(자료형)
- 메모리 해제 후 포인터 교체
- 지역 포인터가 소멸해도 동적 메모리는 유지됨
- nullptr 대입은 메모리 해제가 아님

| 용어 | 의미 |
|---|---|
| Memory Leak | 메모리 해제 누락 |
| Dangling Pointer | 해제된 메모리를 가리키는 포인터 |
| Double Free | 동일 메모리 중복 해제 |
| Use After Free | 해제된 메모리에 접근 |
| Undefined Behavior | 동작이 보장되지 않음 |

## 4. 복사 생성자 및 복사 대입

```cpp
Stack a;
Stack b = a; // 복사 생성자

Stack c;
c = a;       // 복사 대입 연산자
```

기본 복사는 멤버 변수의 값을 그대로 복사한다.
포인터는 주소만 복사하므로 얕은 복사가 발생한다.

동적 메모리를 각각 소유하면 Double Free가 발생할 수 있다.

### 복사 금지

```cpp
Stack() = default;
Stack(const Stack&) = delete;
Stack& operator=(const Stack&) = delete;
```

- default: 컴파일러 기본 구현 사용
- delete: 함수 호출 자체를 금지
- 깊은 복사: 새 메모리를 할당하고 데이터까지 복사

동일 객체를 사용하려면 참조 또는 포인터를 사용한다.

```cpp
Stack& b = a;
Stack* c = &a;
```

### Rule of Three / Five / Zero

- Three: 소멸자, 복사 생성자, 복사 대입
- Five: Three + 이동 생성자, 이동 대입
- Zero: STL 및 스마트 포인터에 리소스 관리를 맡김

## 5. new 실패 및 예외 안전성

일반 new는 할당 실패 시 std::bad_alloc을 발생시킨다.

```cpp
int* arr = new int[32];
```

nothrow는 일반적인 할당 실패 시 nullptr을 반환한다.

```cpp
#include <new>

int* arr = new(std::nothrow) int[32];

if (arr == nullptr)
{
    // 실패 처리
}
```

예외 안전성을 위해 메모리 할당 성공 후
객체의 상태 정보를 변경해야 한다.

```cpp
unsigned int newSize = arraySize * 2;
int* arr = new int[newSize];

// 복사 및 포인터 교체

arraySize = newSize;
```

실무에서는 용량 정수 오버플로도 검사해야 한다.

## 6. 빈 Stack 처리 방법

0이나 -1을 반환하면 실제 데이터와 구분할 수 없다.

### bool + 참조 (Try 패턴)

```cpp
bool tryTop(int& result) const
{
    if (topIndex == 0) return false;

    result = dataArray[topIndex - 1];
    return true;
}
```

### optional (C++17)

```cpp
#include <optional>

std::optional<int> top() const
{
    if (topIndex == 0)
        return std::nullopt;

    return dataArray[topIndex - 1];
}
```

### throw

```cpp
#include <stdexcept>

int top() const
{
    if (topIndex == 0)
        throw std::out_of_range("Empty");

    return dataArray[topIndex - 1];
}
```

## 7. throw와 try-catch

throw는 현재 함수 실행을 중단하고
일치하는 상위 catch로 예외를 전달한다.

```cpp
try
{
    int value = st.top();
}
catch (const std::out_of_range& e)
{
    std::cout << e.what();
}

std::cout << "Continue";
```

- 예외 발생 함수 내부에 try-catch가 없어도 됨
- 여러 상위 함수를 거쳐 예외 전달 가능
- catch 처리 후 try-catch 이후 코드 실행
- 처리되지 않은 예외는 terminate 호출
- Stack Unwinding: 예외 전파 중 스코프를
  벗어나는 지역 객체의 소멸자가 호출되는 과정
- noexcept: 함수 외부로 예외가 전달되지 않음을 명시
- noexcept 위반 시 terminate 호출

### 주요 예외 타입

| 타입 | 의미 |
|---|---|
| std::exception | 표준 예외 기반 클래스 |
| std::bad_alloc | 메모리 할당 실패 |
| std::out_of_range | 범위 초과 |
| std::invalid_argument | 잘못된 인자 |
| std::runtime_error | 실행 중 오류 |

catch (...)는 모든 C++ 예외를 처리한다.

## 8. 프로그램 종료 방식

| 방식 | catch 가능 | 프로그램 종료 |
|---|---|---|
| return | 해당 없음 | 일반 함수에서는 X |
| throw | O | 미처리 시 O |
| abort() | X | O |
| terminate() | X | O |
| exit() | X | O |
| assert() 실패 | X | O |

- abort: 프로세스 비정상 강제 종료
- terminate: 기본적으로 abort 호출
- exit: 프로세스 종료, 자동 지역 객체 소멸자 미호출
- assert: 조건 실패 시 abort 호출
- NDEBUG 정의 시 일반 assert 검사 제거

## 9. 실무 오류 처리 원칙

- 예상 가능한 실패: bool, optional, 오류 코드
- 예외적인 실패: throw, try-catch
- 복구 불가능한 오류: abort 등 종료 정책 고려
- Fail-Fast: 오류를 발견하면 즉시 실패시키는 설계
- 라이브러리는 가능한 한 오류를 호출자에게 전달
- 프로그램 종료 및 복구 여부는 상위 계층에서 결정

## 10. 기타 C++ 문법

- class, struct, enum 정의 마지막에 세미콜론 필요
- const 멤버 함수: 일반 멤버 변수 변경 제한
- size_t: 배열 크기, 원소 개수, 바이트 크기 표현
- sizeof의 반환 타입은 size_t
