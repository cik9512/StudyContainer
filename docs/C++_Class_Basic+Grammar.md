# C++ 클래스 문법 정리

## 1. 자기 참조 구조체 (Self-Referential Structure)

```cpp
struct Node
{
    int v;
    Node* next;
};
```

- 구조체 내부에 자기 자신의 타입을 가리키는 포인터를 선언할 수 있다.
- `Node* next`는 다른 Node 객체의 주소를 저장한다.
- `Node next`는 자기 자신을 무한히 포함하는 구조가 되므로 선언할 수 없다.
- `void*`도 사용할 수 있지만, 멤버 접근 시 형변환이 필요하므로 `Node*`를 사용하는 것이 적절하다.
- 연결 리스트, 트리 등의 자료구조를 구현할 때 사용한다.

## 2. 생성자 (Constructor)

하나의 클래스에 여러 종류의 생성자를 선언할 수 있다.
이를 생성자 오버로딩이라고 한다.

```cpp
class Test
{
public:
    Test() = default;
    Test(int value) {}
    Test(const Test& other) {}
    Test(Test&& other) {}
};
```

| 생성자 | 설명 |
|---|---|
| Test() | 기본 생성자 |
| Test(int value) | 매개변수가 있는 생성자 |
| Test(const Test& other) | 복사 생성자 |
| Test(Test&& other) | 이동 생성자 |

복사 생성자는 일반적으로 자기 클래스 타입의 객체를 const 참조로 전달받는다.

## 3. default와 delete

```cpp
List() = default;
List(const List&) = delete;
List& operator=(const List&) = delete;
```

- `= default`: 컴파일러가 제공하는 기본 구현을 사용한다.
- `= delete`: 해당 함수의 호출을 금지한다.
- delete는 생성자뿐만 아니라 일반 함수에도 사용할 수 있다.
- 매개변수를 사용하지 않는 경우 매개변수 이름을 생략할 수 있다.

복사 생성자를 선언하지 않더라도 컴파일러가 자동으로 선언할 수 있다.
따라서 복사를 명시적으로 금지하려면 `= delete`를 사용해야 한다.

다른 생성자를 직접 선언하면 기본 생성자가 자동으로 선언되지 않으므로, 필요하면 `= default`로 명시한다.

## 4. 객체 복사와 참조

```cpp
Test a;

Test b = a;
Test c(a);
Test& d = a;
Test* e = &a;

b = a;
```

| 코드 | 설명 |
|---|---|
| Test b = a | 복사 생성자 호출 |
| Test c(a) | 복사 생성자 호출 |
| Test& d = a | 동일한 객체를 참조 |
| Test* e = &a | 동일한 객체의 주소 저장 |
| b = a | 복사 대입 연산자 호출 |

- C++에서 객체를 복사하면 별도의 인스턴스가 생성된다.
- C#의 class는 참조 타입이므로 대입 시 동일한 인스턴스를 참조한다.
- C++에서도 참조 또는 포인터를 사용하면 동일한 인스턴스에 접근할 수 있다.

### 얕은 복사와 깊은 복사

- 얕은 복사(Shallow Copy): 포인터가 가리키는 주소값만 복사한다.
- 깊은 복사(Deep Copy): 포인터가 가리키는 데이터까지 별도로 생성하여 복사한다.
- 기본 복사 생성자는 각 멤버를 복사하므로 raw pointer의 경우 주소값만 복사된다.
- 동적 메모리를 소유하는 객체에서 얕은 복사가 발생하면 Double Free 등의 문제가 발생할 수 있다.

## 5. 멤버 초기화 리스트 (Member Initializer List)

```cpp
Test(int v)
    : value(v)
{
}
```

- 생성자 뒤의 `:`는 멤버 초기화 리스트를 의미한다.
- 생성자 본문이 실행되기 전에 멤버 변수를 직접 초기화한다.
- 생성자 본문에서 값을 대입하는 것과 초기화하는 것은 다르다.
- const 및 참조 멤버 변수는 생성자 본문에서 대입하여 초기화할 수 없다.
- 실제 초기화 순서는 클래스 내부의 멤버 변수 선언 순서를 따른다.

```cpp
Test(int a, int b)
    : x(a), y(b)
{
}
```

복사 생성자에도 사용할 수 있다.

```cpp
List(const List& other)
    : head(other.head)
{
}
```

위 코드는 head의 주소값을 복사하므로 얕은 복사이다.

## 6. 연산자 오버로딩 (Operator Overloading)

operator는 C++의 예약어이며, 뒤에 연산 기호를 붙여
해당 연산자의 동작을 직접 구현할 수 있다.

```cpp
Test& operator=(const Test& other)
{
    value = other.value;
    return *this;
}

bool operator==(const Test& other) const
{
    return value == other.value;
}
```

| 연산자 함수 | 호출 방법 |
|---|---|
| operator= | a = b |
| operator== | a == b |
| operator+ | a + b |
| operator[] | a[0] |
| operator() | a() |

```cpp
a = b;
a.operator=(b);
```

위 두 코드는 동일한 멤버 연산자 함수를 호출한다.

복사 대입 연산자는 일반적으로 자기 자신의 참조를 반환한다.
이를 통해 `a = b = c`와 같은 연속 대입이 가능하다.

## 7. const 멤버 함수

```cpp
bool operator==(const Test& other) const
{
    return value == other.value;
}
```

- 매개변수의 const: 전달받은 객체를 해당 참조를 통해 수정하지 못한다.
- 함수 뒤의 const: 자기 객체의 일반 멤버 변수를 수정하지 못한다.
- const 멤버 함수에서는 자기 객체의 non-const 멤버 함수를 호출할 수 없다.
- 지역 변수 및 별도의 non-const 객체는 수정할 수 있다.
- mutable 멤버나 포인터가 가리키는 별도 객체는 예외적으로 수정할 수 있다.

### 사용 목적

- 의도하지 않은 멤버 변수 수정 방지
- 함수의 역할 및 의도 명확화
- const 객체 및 const 참조에서 함수 호출 허용

```cpp
int GetValue() const
{
    return value;
}

void SetValue(int v)
{
    value = v;
}
```

```cpp
void Print(const Test& obj)
{
    obj.GetValue();   // 정상
    obj.SetValue(10); // 컴파일 오류
}
```

이러한 설계 방식을 Const Correctness라고 한다.

## 8. 특수 멤버 함수 (Special Member Functions)

| 함수 | 종류 |
|---|---|
| Test() | 기본 생성자 |
| Test(const Test&) | 복사 생성자 |
| Test(Test&&) | 이동 생성자 |
| Test& operator=(const Test&) | 복사 대입 연산자 |
| Test& operator=(Test&&) | 이동 대입 연산자 |
| ~Test() | 소멸자 |

특수 멤버 함수는 선언 여부 및 클래스 구성에 따라
컴파일러가 자동으로 생성하거나 삭제된 함수로 정의할 수 있다.

## 9. 연결 리스트 클래스 예제

```cpp
class List
{
private:
    struct Node
    {
        int v;
        Node* next;
    };

    Node* head = nullptr;

public:
    // 기본 생성자 자동 구현
    List() = default;

    // 복사 생성자 금지
    List(const List&) = delete;

    // 복사 대입 연산자 금지
    List& operator=(const List&) = delete;

    // 소멸자
    ~List()
    {
        while (head != nullptr)
        {
            Node* p = head;
            head = head->next;
            delete p;
        }
    }
};
```

- Node는 다음 Node의 주소를 저장한다.
- head는 첫 번째 Node의 주소를 저장한다.
- 얕은 복사로 인한 메모리 중복 해제를 방지하기 위해 복사를 금지한다.
- 소멸자에서 동적 할당된 모든 Node의 메모리를 해제한다.
- `= delete`는 함수 호출 금지, `delete p`는 동적 할당 객체의 해제를 의미한다.
- 위 코드는 기본적인 클래스 구조이며, 실제 연결 리스트로 사용하려면 삽입 및 삭제 함수 등을 추가해야 한다.
