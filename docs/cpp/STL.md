# C++ STL 자료구조 및 알고리즘 정리

## 1. vector

- 일반 배열과 유사하지만 크기를 동적으로 변경할 수 있는 동적 배열이다.
- C#의 List<T>와 유사하다.
- 원소들이 연속된 메모리 공간에 저장된다.
- 인덱스를 이용한 접근이 가능하다.
- 중복된 값을 저장할 수 있으며 원소의 순서가 유지된다.
- 멤버 함수와 외부 STL 알고리즘 함수를 이용해 데이터를 관리할 수 있다.

### 주요 멤버 함수

| 함수 | 설명 | 시간복잡도 |
|---|---|---|
| v[i] | 인덱스 접근 | O(1) |
| v.at(i) | 범위 검사 후 인덱스 접근 | O(1) |
| reserve(n) | 메모리 저장 공간 확보 | 재할당 시 O(N) |
| resize(n) | 실제 원소 개수 변경 | 변경 크기에 비례, 재할당 시 O(N) |
| push_back(x) | 마지막에 원소 추가 | 분할상환 O(1) |
| pop_back() | 마지막 원소 삭제 | O(1) |
| size() | 실제 원소 개수 조회 | O(1) |
| capacity() | 확보된 저장 공간 조회 | O(1) |
| front() | 첫 번째 원소 조회 | O(1) |
| back() | 마지막 원소 조회 | O(1) |
| empty() | 비어 있는지 확인 | O(1) |
| insert(it, x) | 특정 위치에 원소 삽입 | O(N) |
| erase(it) | 특정 위치의 원소 삭제 | O(N) |
| clear() | 전체 원소 삭제 | O(N) |
| begin() | 첫 번째 원소의 반복자 반환 | O(1) |
| end() | 마지막 원소 다음 위치의 반복자 반환 | O(1) |

### reserve와 resize의 차이

```cpp
vector<int> v{1, 2, 3};

v.reserve(100);
// size = 3
// capacity >= 100

v.resize(100);
// size = 100
// capacity >= 100
```

- reserve는 메모리 공간만 확보한다.
- resize는 실제 원소 개수를 변경한다.
- reserve로 확보한 공간에 size를 넘어 인덱스로 접근하면 안 된다.

---

## 2. Iterator (반복자)

- 컨테이너 내부의 특정 원소 위치를 나타내는 객체이다.
- 포인터와 유사하게 원소에 접근할 수 있다.
- 역참조를 통해 실제 값을 조회하거나 수정할 수 있다.
- 지원하는 연산은 반복자 종류에 따라 다르다.

```cpp
vector<int> v{10, 20, 30};

auto it = v.begin();

cout << *it;             // 10

*it = 100;               // 원본 수정
cout << v[0];            // 100

++it;
cout << *it;             // 20

cout << it - v.begin();  // 인덱스 1
```

### begin과 end

- begin(): 첫 번째 원소를 가리킨다.
- end(): 마지막 원소 바로 다음 위치를 나타낸다.
- end()는 실제 원소를 가리키지 않으므로 역참조하면 안 된다.
- 빈 컨테이너에서는 begin()과 end()가 같다.

### 반복자 종류

| 종류 | 지원하는 대표 연산 | 자료구조 |
|---|---|---|
| Forward | ++it | unordered_map, unordered_set |
| Bidirectional | ++it, --it | list, map, set |
| Random Access | ++it, --it, it+n, it1-it2 | vector, deque |
| Contiguous | Random Access + 연속 메모리 | vector(int 등), array |

- vector는 반복자끼리 빼서 인덱스를 구할 수 있다.
- list나 unordered_map에서는 반복자끼리 뺄 수 없다.

---

## 3. STL 알고리즘

sort, remove, find, lower_bound 등은 vector의 멤버 함수가 아니라 외부 STL 알고리즘 함수이다.

```cpp
#include <algorithm>
```

STL은 컨테이너와 알고리즘을 분리하고 반복자를 통해 연결한다.

### sort

- 지정한 범위의 원소를 정렬한다.
- 반환값은 void이다.
- 반복자를 통해 원본 데이터를 직접 수정한다.
- Random Access Iterator를 지원해야 한다.
- 시간복잡도: O(N log N)

```cpp
vector<int> v{3, 1, 2};

// 오름차순
sort(v.begin(), v.end());

// 내림차순
sort(v.begin(), v.end(), greater<int>());
```

### sort를 사용할 수 있는 자료구조

| 자료구조 | std::sort 사용 가능 |
|---|---|
| 일반 배열 | O |
| array | O |
| vector | O |
| deque | O |
| string | O |
| list | X (자체 sort 멤버 함수 사용) |
| unordered_map | X |
| unordered_set | X |
| stack | X |
| queue | X |
| priority_queue | X |

```cpp
int arr[]{3, 1, 2};
sort(arr, arr + 3);

list<int> l{3, 1, 2};
l.sort();
```

### 일부 범위 정렬

```cpp
vector<int> v{5, 4, 3, 2, 1};

sort(v.begin() + 1, v.begin() + 4);

// 결과: {5, 2, 3, 4, 1}
```

STL 알고리즘은 일반적으로 [first, last) 범위를 사용한다.
first는 포함하고 last는 포함하지 않는다.

### greater와 less

greater<int>()는 두 정수를 비교하는 함수 객체이다.

```cpp
greater<int> comp;

comp(5, 3); // true
comp(3, 5); // false
```

내부적으로 다음과 유사하게 구현되어 있다.

```cpp
template<typename T>
struct Greater
{
    bool operator()(const T& a, const T& b) const
    {
        return a > b;
    }
};
```

| 함수 객체 | 비교 연산 |
|---|---|
| less<int>() | a < b |
| greater<int>() | a > b |
| equal_to<int>() | a == b |
| not_equal_to<int>() | a != b |
| less_equal<int>() | a <= b |
| greater_equal<int>() | a >= b |

람다 함수로도 동일하게 구현할 수 있다.

```cpp
sort(v.begin(), v.end(), [](int a, int b) {
    return a > b;
});
```

정렬 비교 함수에는 greater_equal이나 less_equal을 사용하면 안 된다.

### lower_bound / upper_bound

- 이진 탐색을 이용하여 특정 조건을 만족하는 첫 번째 원소의 반복자를 반환한다.
- 일반적인 사용에서는 배열이 정렬되어 있어야 한다.
- vector 기준 시간복잡도: O(log N)
- 해당 조건을 만족하는 원소가 없으면 end()를 반환한다.

```cpp
vector<int> v{1, 2, 2, 2, 3, 4};

auto lower = lower_bound(v.begin(), v.end(), 2);
auto upper = upper_bound(v.begin(), v.end(), 2);

cout << lower - v.begin(); // 1
cout << upper - v.begin(); // 4
```

| 함수 | 오름차순 | 내림차순 + greater<int>() |
|---|---|---|
| lower_bound | 이상(>=) | 이하(<=) |
| upper_bound | 초과(>) | 미만(<) |
| lower_bound - 1 | 미만(<) | 초과(>) |
| upper_bound - 1 | 이하(<=) | 이상(>=) |

lower_bound는 comp(원소, 찾는 값)이 처음으로 false가 되는 위치를 반환한다.

upper_bound는 comp(찾는 값, 원소)가 처음으로 true가 되는 위치를 반환한다.

### 내림차순 탐색

```cpp
vector<int> v{5, 4, 3, 2, 1};

auto lower = lower_bound(
    v.begin(), v.end(), 2, greater<int>()
);

auto upper = upper_bound(
    v.begin(), v.end(), 2, greater<int>()
);

cout << lower - v.begin(); // 3 (값 2)
cout << upper - v.begin(); // 4 (값 1)
```

정렬할 때 사용한 비교 함수와 탐색할 때 사용하는 비교 함수가 일치해야 한다.

### 특정 값의 존재 여부 확인

```cpp
auto it = lower_bound(v.begin(), v.end(), 2);

if (it != v.end() && *it == 2)
{
    cout << it - v.begin();
}
```

### 특정 값의 등장 횟수

```cpp
int count = upper_bound(v.begin(), v.end(), 2)
          - lower_bound(v.begin(), v.end(), 2);
```

### binary_search

- 정렬된 범위에서 특정 값의 존재 여부를 bool로 반환한다.
- vector 기준 시간복잡도: O(log N)

```cpp
bool exists = binary_search(v.begin(), v.end(), 2);
```

### find

- 원소를 순차적으로 탐색한다.
- 특정 값의 반복자를 반환한다.
- 값이 없으면 end()를 반환한다.
- 정렬이 필요하지 않다.
- 시간복잡도: O(N)

```cpp
auto it = find(v.begin(), v.end(), 3);

if (it != v.end())
{
    cout << *it;
}
```

### remove / erase

- remove는 삭제할 값 이외의 원소들을 앞으로 이동시킨다.
- remove는 실제 컨테이너의 크기를 줄이지 않는다.
- erase를 호출해야 실제로 원소가 삭제된다.

```cpp
vector<int> v{1, 3, 2, 3, 4};

v.erase(
    remove(v.begin(), v.end(), 3),
    v.end()
);

// 결과: {1, 2, 4}
```

이를 Erase-Remove Idiom이라고 한다.

C++20부터는 다음과 같이 사용할 수 있다.

```cpp
std::erase(v, 3);
```

### 주요 STL 알고리즘 정리

| 함수 | 원본 수정 | 반환값 |
|---|---|---|
| sort | O | void |
| reverse | O | void |
| fill | O | void |
| remove | O | 새로운 논리적 종료 반복자 |
| find | X | 반복자 |
| lower_bound | X | 반복자 |
| upper_bound | X | 반복자 |
| binary_search | X | bool |
| count | X | 개수 |
| max_element | X | 반복자 |
| min_element | X | 반복자 |

---

## 4. unordered_map

- C#의 Dictionary<TKey, TValue>와 유사하다.
- Key와 Value를 한 쌍으로 저장한다.
- 내부적으로 해시 테이블을 이용한다.
- Key의 해시값을 이용해 원소를 탐색한다.
- Key는 중복될 수 없지만 Value는 중복될 수 있다.
- 원소의 저장 순서 및 순회 순서는 보장되지 않는다.
- 연속된 메모리 공간에 저장되는 것이 보장되지 않는다.
- 삽입, 검색, 삭제는 평균 O(1), 최악 O(N)이다.

```cpp
#include <unordered_map>

unordered_map<string, int> m;

m["apple"] = 10;
m["banana"] = 20;

++m["orange"]; // Key가 없으면 int 기본값 0으로 생성 후 증가
```

### find

```cpp
auto it = m.find("apple");

if (it != m.end())
{
    cout << it->first;  // Key: apple
    cout << it->second; // Value: 10
}
```

- find는 Value가 아닌 Key를 기준으로 검색한다.
- Key가 존재하면 Key-Value 쌍의 반복자를 반환한다.
- 존재하지 않으면 end()를 반환한다.
- end()는 마지막 인덱스가 아니다.
- find는 존재하지 않는 Key를 새로 생성하지 않는다.

### C++17 if 초기화 문법

```cpp
if (auto it = m.find("apple"); it != m.end())
{
    cout << it->second;
}
```

### 주요 멤버 함수

| 함수 | 설명 |
|---|---|
| m[key] | Value 접근, Key가 없으면 생성 |
| m.at(key) | Value 접근, Key가 없으면 예외 발생 |
| m.find(key) | Key 검색 및 반복자 반환 |
| m.count(key) | Key 존재 여부 (0 또는 1) |
| m.contains(key) | Key 존재 여부 (C++20) |
| m.insert({key, value}) | Key-Value 추가 |
| m.erase(key) | Key 기준 원소 삭제 |
| m.size() | 원소 개수 조회 |
| m.empty() | 비어 있는지 확인 |
| m.clear() | 전체 원소 삭제 |

### 순회

```cpp
for (const auto& p : m)
{
    cout << p.first << " " << p.second << "\n";
}
```

C++17 구조적 바인딩을 이용하면 다음과 같이 작성할 수 있다.

```cpp
for (const auto& [key, value] : m)
{
    cout << key << " " << value << "\n";
}
```

### 주요 활용

- 특정 값의 등장 횟수 계산
- 빠른 Key 검색
- Two Sum
- 문자 빈도 계산
- 데이터 그룹화

```cpp
unordered_map<int, int> freq;

for (int n : nums)
{
    ++freq[n];
}
```

---

## 5. unordered_set

- C#의 HashSet<T>와 유사하다.
- unordered_map과 달리 Value 없이 Key만 저장한다.
- 내부적으로 해시 테이블을 이용한다.
- vector를 이용해 구현된 자료구조라고 단정할 수 없다.
- 동일한 값을 중복 저장할 수 없다.
- 원소의 순회 순서가 보장되지 않는다.
- 인덱스 접근이 불가능하다.
- 특정 값의 존재 여부를 빠르게 확인할 때 사용한다.
- 삽입, 검색, 삭제는 평균 O(1), 최악 O(N)이다.

```cpp
#include <unordered_set>

unordered_set<int> s;

s.insert(10);
s.insert(20);
s.insert(10); // 중복이므로 추가되지 않음

cout << s.size(); // 2
```

### 주요 멤버 함수

| 함수 | 설명 |
|---|---|
| s.insert(x) | 원소 추가 |
| s.erase(x) | 원소 삭제 |
| s.find(x) | 원소 검색 및 반복자 반환 |
| s.count(x) | 존재 여부 (0 또는 1) |
| s.contains(x) | 존재 여부 (C++20) |
| s.size() | 원소 개수 조회 |
| s.empty() | 비어 있는지 확인 |
| s.clear() | 전체 원소 삭제 |

### 주요 활용

- 중복 검사
- 특정 값의 존재 여부 확인
- 방문 여부 관리
- 중복 데이터 제거
- 두 집합의 공통 원소 탐색

### 중복 검사 예제

```cpp
bool containsDuplicate(const vector<int>& nums)
{
    unordered_set<int> seen;

    for (int n : nums)
    {
        if (seen.count(n))
            return true;

        seen.insert(n);
    }

    return false;
}
```

- 시간복잡도: 평균 O(N)
- 공간복잡도: O(N)

---

## 6. stack

- LIFO(Last In First Out) 자료구조이다.
- FILO(First In Last Out)와 동일한 의미이다.
- 마지막에 삽입한 원소를 가장 먼저 삭제한다.
- 삽입과 삭제가 동일한 방향에서 이루어진다.
- 기본 내부 컨테이너는 deque이다.
- 인덱스 접근을 지원하지 않는다.

```cpp
#include <stack>

stack<int> st;

st.push(1);
st.push(2);
st.push(3);

cout << st.top(); // 3

st.pop();

cout << st.top(); // 2
```

### 주요 멤버 함수

| 함수 | 설명 | 시간복잡도 |
|---|---|---|
| push(x) | 맨 위에 원소 추가 | O(1) |
| pop() | 맨 위의 원소 삭제 | O(1) |
| top() | 맨 위의 원소 조회 | O(1) |
| size() | 원소 개수 조회 | O(1) |
| empty() | 비어 있는지 확인 | O(1) |

pop()은 값을 반환하지 않고 삭제만 수행한다.

```cpp
if (!st.empty())
{
    int value = st.top();
    st.pop();
}
```

### 주요 활용

- 괄호 유효성 검사
- DFS
- 역순 처리
- Undo 기능
- Monotonic Stack

---

## 7. queue

- FIFO(First In First Out) 자료구조이다.
- 먼저 삽입한 원소를 가장 먼저 삭제한다.
- 뒤에서 삽입하고 앞에서 삭제한다.
- front와 back을 이용해 양쪽 원소를 조회할 수 있다.
- 뒤쪽 원소의 직접 삭제는 지원하지 않는다.
- 기본 내부 컨테이너는 deque이다.
- 인덱스 접근을 지원하지 않는다.

```cpp
#include <queue>

queue<int> q;

q.push(1);
q.push(2);
q.push(3);

cout << q.front(); // 1
cout << q.back();  // 3

q.pop();

cout << q.front(); // 2
```

### 주요 멤버 함수

| 함수 | 설명 | 시간복잡도 |
|---|---|---|
| push(x) | 뒤에 원소 추가 | O(1) |
| pop() | 앞의 원소 삭제 | O(1) |
| front() | 첫 번째 원소 조회 | O(1) |
| back() | 마지막 원소 조회 | O(1) |
| size() | 원소 개수 조회 | O(1) |
| empty() | 비어 있는지 확인 | O(1) |

pop()은 값을 반환하지 않는다.

### 주요 활용

- BFS
- 작업 대기열
- 메시지 처리
- 순차적인 데이터 처리

---

## 8. deque

- Double Ended Queue의 약자이다.
- 앞뒤 양쪽에서 원소의 삽입 및 삭제가 가능하다.
- 인덱스를 이용한 접근이 가능하다.
- 일반적으로 여러 메모리 블록으로 구성된다.
- vector와 달리 전체 원소의 연속된 메모리 저장이 보장되지 않는다.

```cpp
#include <deque>

deque<int> d;

d.push_front(1);
d.push_back(2);
d.push_front(3);

// {3, 1, 2}

cout << d.front(); // 3
cout << d.back();  // 2
cout << d[1];     // 1
```

### 주요 멤버 함수

| 함수 | 설명 | 시간복잡도 |
|---|---|---|
| push_front(x) | 앞에 원소 추가 | O(1) |
| push_back(x) | 뒤에 원소 추가 | O(1) |
| pop_front() | 앞의 원소 삭제 | O(1) |
| pop_back() | 뒤의 원소 삭제 | O(1) |
| front() | 첫 번째 원소 조회 | O(1) |
| back() | 마지막 원소 조회 | O(1) |
| d[i] | 인덱스 접근 | O(1) |
| insert(it, x) | 중간에 원소 삽입 | O(N) |
| erase(it) | 중간의 원소 삭제 | O(N) |
| size() | 원소 개수 조회 | O(1) |
| empty() | 비어 있는지 확인 | O(1) |

### vector와 차이

- vector의 앞쪽 삽입 및 삭제는 O(N)이다.
- deque의 앞쪽 삽입 및 삭제는 O(1)이다.
- vector는 연속된 메모리를 사용한다.
- deque는 연속된 메모리를 보장하지 않는다.
- 둘 다 인덱스 접근이 가능하다.

### 주요 활용

- 양방향 데이터 처리
- Sliding Window
- Monotonic Queue

---

## 9. priority_queue

- 우선순위 큐 자료구조이다.
- 삽입 순서가 아닌 원소의 우선순위에 따라 삭제한다.
- 내부적으로 Heap 자료구조를 사용한다.
- 기본 내부 컨테이너는 vector이다.
- 기본적으로 Max Heap을 사용한다.
- 전체 원소가 정렬된 상태를 유지하지 않는다.
- 우선순위가 가장 높은 원소가 top에 위치한다.
- 인덱스 접근을 지원하지 않는다.

사용자 관점에서는 우선순위 순서대로 원소를 꺼낼 수 있는
컨테이너라고 이해하면 된다.

### Max Heap

가장 큰 값이 가장 높은 우선순위를 가진다.

```cpp
#include <queue>

priority_queue<int> pq;

pq.push(3);
pq.push(1);
pq.push(5);
pq.push(2);

cout << pq.top(); // 5

pq.pop();

cout << pq.top(); // 3
```

### Min Heap

가장 작은 값이 가장 높은 우선순위를 가진다.

```cpp
priority_queue<int, vector<int>, greater<int>> pq;

pq.push(3);
pq.push(1);
pq.push(5);

cout << pq.top(); // 1
```

### 템플릿 인자

```cpp
priority_queue<
    int,           // 원소 타입
    vector<int>,   // 내부 컨테이너
    greater<int>   // 비교 함수 객체 타입
> pq;
```

sort 등에 전달하는 greater<int>()는 함수 객체이고,
priority_queue에 지정하는 greater<int>는 함수 객체의 타입이다.

### Heap의 내부 구조

Heap은 논리적으로 완전 이진 트리 구조를 가진다.

Max Heap 예시:

          9
        /   \
       5     7
      / \
     1   3

내부 vector:

[9, 5, 7, 1, 3]

부모 노드가 자식 노드보다 크거나 같다는 조건만 유지한다.
따라서 전체 원소를 정렬할 필요가 없다.

0부터 시작하는 인덱스 기준:

- 부모 노드: (i - 1) / 2
- 왼쪽 자식 노드: 2 * i + 1
- 오른쪽 자식 노드: 2 * i + 2

### 주요 멤버 함수

| 함수 | 설명 | 시간복잡도 |
|---|---|---|
| push(x) | 원소 추가 | 분할상환 O(log N) |
| pop() | 최고 우선순위 원소 삭제 | O(log N) |
| top() | 최고 우선순위 원소 조회 | O(1) |
| size() | 원소 개수 조회 | O(1) |
| empty() | 비어 있는지 확인 | O(1) |

기본 vector에서 재할당이 발생하면 개별 push는 O(N)이 될 수 있다.

### 주요 활용

- 최댓값 및 최솟값 반복 추출
- 작업 스케줄링
- Top K 문제
- 다익스트라 알고리즘
- 여러 정렬된 데이터 병합

---

## 10. list

- Doubly Linked List(이중 연결 리스트) 자료구조이다.
- C#의 LinkedList<T>와 유사하다.
- C#의 List<T>는 C++의 vector와 유사하다.
- 각 원소는 이전 노드 및 다음 노드와 연결된다.
- 원소가 연속된 메모리에 저장되는 것이 보장되지 않는다.
- 인덱스를 이용한 접근이 불가능하다.
- 삽입 및 삭제 위치의 반복자를 알고 있다면 O(1)에 처리 가능하다.
- 특정 위치나 값을 찾기 위한 탐색은 O(N)이다.

### 내부 구조

개념적으로 각 Node는 다음과 같은 구조를 가진다.

```cpp
struct Node
{
    Node* prev;
    int value;
    Node* next;
};
```

메모리 연결 구조:

[prev | 10 | next] <-> [prev | 20 | next] <-> [prev | 30 | next]

실제 멤버 구성 및 배치는 STL 구현에 따라 달라질 수 있다.

### 기본 사용법

```cpp
#include <list>

list<int> l{1, 2, 3};

l.push_front(0);
l.push_back(4);

l.pop_front();
l.pop_back();
```

### 주요 멤버 함수

| 함수 | 설명 | 시간복잡도 |
|---|---|---|
| push_front(x) | 앞에 원소 추가 | O(1) |
| push_back(x) | 뒤에 원소 추가 | O(1) |
| pop_front() | 앞의 원소 삭제 | O(1) |
| pop_back() | 뒤의 원소 삭제 | O(1) |
| front() | 첫 번째 원소 조회 | O(1) |
| back() | 마지막 원소 조회 | O(1) |
| insert(it, x) | 반복자 위치에 원소 추가 | O(1) |
| erase(it) | 반복자 위치의 원소 삭제 | O(1) |
| remove(x) | 특정 값의 모든 원소 삭제 | O(N) |
| sort() | 자체 정렬 함수 | O(N log N) |
| reverse() | 순서 반전 | O(N) |
| size() | 원소 개수 조회 | O(1) |

### splice

원소를 복사하지 않고 노드의 연결 관계를 변경한다.

```cpp
list<int> l{1, 2};

l.splice(l.begin(), l, prev(l.end()));

// 결과: {2, 1}
```

- 첫 번째 인자: 이동할 목적지
- 두 번째 인자: 원본 리스트
- 세 번째 인자: 이동할 원소의 반복자
- 단일 노드 이동은 O(1)이다.

### 주요 활용

- 특정 위치에서 빈번한 삽입 및 삭제
- LRU Cache
- 반복자의 유효성을 유지해야 하는 경우

---

## 11. 자료구조 전체 비교

| 자료구조 | 내부 구조 | C# 대응 | 주요 특징 |
|---|---|---|---|
| vector | 동적 배열 | List<T> | 연속 메모리, 인덱스 접근 |
| unordered_map | 해시 테이블 | Dictionary<K,V> | Key-Value 검색 |
| unordered_set | 해시 테이블 | HashSet<T> | 중복 제거, 존재 여부 |
| stack | 기본 deque | Stack<T> | LIFO |
| queue | 기본 deque | Queue<T> | FIFO |
| deque | 일반적으로 분할 배열 | 직접 대응 없음 | 양방향 삽입 및 삭제 |
| priority_queue | 기본 vector 기반 Heap | PriorityQueue<T,P> | 우선순위 기반 추출 |
| list | 이중 연결 리스트 | LinkedList<T> | 노드 단위 삽입 및 삭제 |

※ C++ priority_queue는 기본적으로 Max Heap이고,
C# PriorityQueue는 기본적으로 낮은 우선순위 값부터 추출한다.

### 시간복잡도 비교

| 자료구조 | 인덱스 접근 | 값 또는 Key 검색 | 앞 삽입/삭제 | 뒤 삽입/삭제 |
|---|---|---|---|---|
| vector | O(1) | O(N) | O(N) | 분할상환 O(1) |
| unordered_map | 불가 | 평균 O(1), Key 기준 | 해당 없음 | 해당 없음 |
| unordered_set | 불가 | 평균 O(1) | 해당 없음 | 해당 없음 |
| deque | O(1) | O(N) | O(1) | O(1) |
| list | 불가 | O(N) | O(1) | O(1) |

### 자료구조 선택 기준

- 인덱스 접근 및 데이터 저장: vector
- Key에 대응하는 Value 검색: unordered_map
- 특정 값의 존재 여부 및 중복 검사: unordered_set
- 가장 최근에 삽입한 원소 처리: stack
- 가장 먼저 삽입한 원소 처리: queue
- 앞뒤 양방향 삽입 및 삭제: deque
- 최댓값 또는 최솟값 반복 추출: priority_queue
- 위치를 알고 있는 원소의 반복적인 삽입 및 삭제: list

---

## 12. 주요 헤더 파일

```cpp
#include <iostream>
#include <vector>
#include <array>
#include <string>
#include <algorithm>
#include <functional>
#include <iterator>
#include <unordered_map>
#include <unordered_set>
#include <stack>
#include <queue>
#include <deque>
#include <list>

using namespace std;
```

---

## 13. 주의사항

- 빈 컨테이너에서 front(), back(), top(), pop()을 호출하지 않는다.
- end()를 역참조하지 않는다.
- begin() 이전 위치로 반복자를 이동시키지 않는다.
- vector의 인덱스 범위를 초과하지 않는다.
- vector 재할당 시 기존 반복자와 포인터가 무효화될 수 있다.
- unordered_map에서 operator[]를 사용하면 새로운 Key가 생성될 수 있다.
- unordered_map과 unordered_set에서 rehash가 발생하면 기존 반복자가 무효화된다.
- 해시 테이블의 O(1)은 평균 시간복잡도이며 최악의 경우 O(N)이다.
- binary_search, lower_bound, upper_bound 사용 전 정렬 조건을 확인한다.
- list의 삽입 및 삭제가 O(1)이라는 것은 해당 위치의 반복자를 이미 알고 있는 경우이다.
- priority_queue는 전체 정렬된 자료구조가 아니다.
- stack, queue, priority_queue의 pop()은 값을 반환하지 않는다.
