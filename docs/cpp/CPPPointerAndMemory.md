# C++ 포인터 및 메모리 관리

## 1. default와 delete

```cpp
List() = default;
List(const List&) = delete;
List& operator=(const List&) = delete;
```

- 생성자를 직접 선언하면 기본 생성자가 자동으로 선언되지 않는다.
- 복사 생성자를 = delete로 선언하는 경우에도 동일하다.
- 따라서 기본 생성자를 사용하려면 명시적으로 선언해야 한다.
- = default는 컴파일러가 알고 있는 기본 구현을 사용하도록 요청하는 문법이다.
- = delete는 해당 함수의 사용을 금지하는 문법이다.

## 2. 암시적 형변환 (Implicit Conversion)

C++에서는 정수 및 포인터를 bool 타입으로 암시적 변환할 수 있다.

```cpp
bool a = true;
bool b = false;

bool c = 100;     // true
bool d = 0;       // false
bool e = nullptr; // 직접 대입 초기화에서는 컴파일 오류
```

| 타입 | false | true |
|---|---|---|
| 정수 | 0 | 0이 아닌 값 |
| 포인터 | nullptr | null이 아닌 포인터 |

```cpp
if (head)            // if (head != nullptr)
if (!head)           // if (head == nullptr)
while (head)         // while (head != nullptr)
```

조건문에서 포인터 자체의 주소값이 변경되는 것은 아니다.
조건을 판단할 때만 bool로 변환된다.

단, nullptr이 아니라고 해서 유효한 메모리를 가리키는 것은 아니다.

## 3. 연결 리스트의 PushFront

```cpp
struct Node
{
    int v;
    Node* next;
};

Node* head = nullptr;

void pushFront(int x)
{
    head = new Node{x, head};
}
```

위 코드를 풀어서 작성하면 다음과 같다.

```cpp
void pushFront(int x)
{
    Node* newNode = new Node;

    newNode->v = x;
    newNode->next = head;

    head = newNode;
}
```

동작 순서:

1. 새로운 Node 객체를 동적 할당한다.
2. 새로운 Node의 v에 x를 저장한다.
3. 새로운 Node의 next에 기존 head의 주소값을 복사한다.
4. head에 새로운 Node의 주소값을 대입한다.

기존 상태:

head -> [1] -> nullptr

pushFront(5) 호출 이후:

head -> [5] -> [1] -> nullptr

- head는 Node 객체 자체가 아니라 주소를 저장하는 포인터 변수이다.
- head의 주소값을 변경해도 기존 Node 객체는 변경되지 않는다.
- next에 기존 head의 주소값을 복사했으므로 자기 자신을 가리키지 않는다.
- 시간복잡도는 O(1)이다.

## 4. 포인터 변수와 동적 할당 객체

```cpp
void pushFront(int x)
{
    Node* newNode = new Node{x, head};
    head = newNode;
}
```

- newNode는 지역 포인터 변수이다.
- new Node는 동적으로 할당된 객체이다.
- 함수 종료 시 지역 포인터 변수인 newNode는 자동으로 소멸한다.
- 동적으로 할당된 Node 객체는 자동으로 해제되지 않는다.
- head가 해당 객체를 가리키고 있으므로 계속 접근할 수 있다.

포인터 변수의 생명주기와 포인터가 가리키는 객체의 생명주기는 별개이다.

## 5. delete와 nullptr

```cpp
int* p = new int(10);

delete p;
p = nullptr;
```

| 코드 | 설명 |
|---|---|
| new int(10) | 객체 동적 할당 |
| delete p | 포인터가 가리키는 객체 해제 |
| p = nullptr | 포인터에 저장된 주소 초기화 |
| p = q | q의 주소값을 p에 복사 |

delete는 포인터 변수 자체를 삭제하는 것이 아니다.
nullptr 대입은 포인터가 가리키는 객체를 해제하지 않는다.

### Memory Leak (메모리 누수)

```cpp
int* p = new int(10);

p = nullptr;
```

메모리를 해제하지 않고 접근 가능한 주소를 잃어버린 경우이다.

### Dangling Pointer (댕글링 포인터)

```cpp
int* p = new int(10);
int* q = p;

delete p;
p = nullptr;
```

q는 이미 해제된 메모리를 가리키는 댕글링 포인터가 된다.
p를 nullptr로 변경해도 q에는 영향을 주지 않는다.

### Double Free (중복 해제)

```cpp
int* p = new int(10);
int* q = p;

delete p;
delete q; // 잘못된 동작
```

동일한 메모리를 두 번 해제하는 문제이다.

## 6. 연결 리스트의 소멸자

```cpp
~List()
{
    while (head)
    {
        auto p = head;
        head = head->next;
        delete p;
    }
}
```

1. p에 현재 head의 주소값을 복사한다.
2. head를 다음 Node로 이동시킨다.
3. p가 가리키는 기존 Node를 해제한다.
4. head가 nullptr이 될 때까지 반복한다.

기존 Node를 해제하기 전에 다음 Node의 주소를 확보해야 한다.

시간복잡도: O(N)

## 7. C++과 C#의 bool

| 타입 | 크기 |
|---|---|
| C++ bool | 일반적으로 1 Byte |
| C# bool | 1 Byte |
| C# bool 기본 마샬링 표현 | 4 Bytes |
| Windows API BOOL | 4 Bytes |

```csharp
sizeof(bool);            // 1
Marshal.SizeOf<bool>(); // 4
```

C#의 bool 자체가 4바이트인 것이 아니라,
Windows API의 BOOL과 호환하기 위한 기본 마샬링 표현이 4바이트이다.

## 8. 마샬링 (Marshalling)

서로 다른 실행 환경 또는 메모리 표현 사이에서
데이터를 호환되도록 변환하는 과정이다.

대표적인 사용 사례:

- C#과 C++ DLL 간 데이터 전달
- 바이너리 데이터를 구조체로 변환
- 구조체 내부 배열의 비관리 메모리 표현 지정
- 구조체의 메모리 배치 및 정렬 지정

```csharp
[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct Data
{
    public int Id;

    [MarshalAs(UnmanagedType.ByValArray, SizeConst = 4)]
    public int[] Values;
}
```

| 설정 및 함수 | 설명 |
|---|---|
| LayoutKind.Sequential | 멤버 선언 순서대로 배치 |
| LayoutKind.Explicit | 멤버 위치 직접 지정 |
| Pack = 1 | 멤버 정렬 단위를 1바이트로 제한 |
| MarshalAs | 비관리 데이터 표현 지정 |
| ByValArray | 구조체 내부 고정 길이 배열 표현 |
| SizeConst | 고정 배열의 원소 개수 지정 |
| UnmanagedType.I1 | 1바이트 정수 표현 지정 |
| Marshal.SizeOf | 비관리 표현 기준 크기 조회 |
| Marshal.PtrToStructure | 비관리 메모리를 구조체로 변환 |
| Marshal.StructureToPtr | 구조체를 비관리 메모리에 기록 |
| Marshal.Copy | 관리·비관리 메모리 간 데이터 복사 |
| Marshal.AllocHGlobal | 비관리 메모리 할당 |
| Marshal.FreeHGlobal | 비관리 메모리 해제 |

C#의 배열은 참조 타입이지만 ByValArray를 사용하면
비관리 메모리에서 고정 길이 배열로 표현할 수 있다.

마샬링은 엔디안 변환을 자동으로 처리하지 않는다.

### 관련 개념 비교

- Parsing: 원시 데이터를 해석하는 과정
- Marshalling: 서로 다른 메모리 표현 간 변환 과정
- Serialization: 저장 및 전송을 위한 데이터 형식 변환 과정
