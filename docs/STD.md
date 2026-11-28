C++ STL 자료구조 및 알고리즘 정리
1. vector — 동적 배열
- C#의 List<T>와 유사하다.
- 원소를 연속된 메모리에 저장하며, 중복을 허용하고 원소 순서를 유지한다.
- 인덱스 접근은 O(1)이다.
- reserve()는 저장 공간(capacity)을 확보하고, resize()는 실제 원소 개수(size)를 변경한다.
- sort, remove, lower_bound, upper_bound, binary_search는 vector의 멤버 함수가 아니라 <algorithm>의 함수이다.
#include <vector>
#include <algorithm>
#include <functional>
using namespace std;

vector<int> v{3, 1, 2};
v.reserve(100);      // 저장 공간 확보
v.resize(5);         // 원소 개수를 5개로 변경
v.push_back(4);      // 마지막에 추가
v.pop_back();        // 마지막 원소 삭제 (비어 있지 않을 때)
v.size();            // 원소 개수
v.capacity();        // 확보된 저장 공간
v[0];                // 인덱스 접근
v.front();           // 첫 번째 원소
v.back();            // 마지막 원소
v.empty();           // 비어 있는지 확인

sort(v.begin(), v.end());                 // 오름차순
v.erase(remove(v.begin(), v.end(), 3), v.end()); // 값 3 모두 삭제
// std::erase(v, 3);                       // C++20 이상
정렬 및 이진 탐색
sort(v.begin(), v.end());
auto lo = lower_bound(v.begin(), v.end(), 2);
auto hi = upper_bound(v.begin(), v.end(), 2);
bool found = binary_search(v.begin(), v.end(), 2);

if (lo != v.end()) {
    auto index = lo - v.begin(); // 반복자를 인덱스로 변환
    int value = *lo;
}

// 내림차순: 정렬과 탐색의 비교 함수를 일치시킨다.
sort(v.begin(), v.end(), greater<int>());
auto a = lower_bound(v.begin(), v.end(), 2, greater<int>());
auto b = upper_bound(v.begin(), v.end(), 2, greater<int>());
bool exists = binary_search(v.begin(), v.end(), 2, greater<int>());
함수	오름차순	내림차순 (greater<int>())
lower_bound	이상인 첫 위치	이하인 첫 위치
upper_bound	초과인 첫 위치	미만인 첫 위치
binary_search	존재 여부(bool)	존재 여부(bool)


- 탐색 결과가 없으면 end()를 반환한다 (binary_search는 false).
- end()는 마지막 원소 다음 위치이며 역참조하면 안 된다.
- 정렬된 vector에서 upper_bound - lower_bound로 특정 값의 개수를 구할 수 있다.
- greater<int>()는 두 값에 대해 a > b를 반환하는 함수 객체이다.
- 이진 탐색은 비교 함수에 맞게 정렬된 범위에서 사용한다.
2. unordered_map — 해시 기반 Key-Value 자료구조
- C#의 Dictionary<TKey, TValue>와 유사하다.
- Key와 Value를 저장하며 Key 중복은 허용하지 않는다.
- 해시 함수로 Key를 검색한다. 삽입, 검색, 삭제는 평균 O(1), 최악 O(N)이다.
- 삽입 순서 및 정렬 순서를 보장하지 않는다.
#include <unordered_map>
#include <string>
using namespace std;

unordered_map<string, int> m;
m["apple"] = 10;
++m["banana"]; // 없는 Key는 int 기본값 0으로 생성 후 증가

auto it = m.find("apple"); // Key 검색
if (it != m.end()) {
    auto key = it->first;    // apple
    auto value = it->second; // 10
}
m.count("apple"); // 존재하면 1, 없으면 0
m.erase("apple"); // Key로 삭제
find()는 Key 자체가 아닌 Key-Value 쌍의 반복자를 반환한다. 실패하면 m.end()를 반환한다. m[key]는 없는 Key를 생성하므로 존재 여부만 확인할 때는 find(), count() 또는 C++20의 contains()를 사용한다.
3. unordered_set — 해시 기반 집합
- C#의 HashSet<T>와 유사하다.
- unordered_map에서 별도의 Value가 없는 형태로 이해할 수 있다.
- 원소 자체가 Key이며, 중복을 허용하지 않는다.
- 해시 테이블 기반이며 vector 기반이 아니다. 메모리 연속성과 원소 순서를 보장하지 않는다.
- 인덱스 접근은 불가능하다.
- 삽입, 검색, 삭제는 평균 O(1), 최악 O(N)이다.
- 중복 검사, 방문 여부 관리, 집합 비교 등에 자주 사용한다.
#include <unordered_set>
using namespace std;

unordered_set<int> s;
s.insert(3);
s.insert(3); // 중복 삽입되지 않음
s.count(3);  // 1
s.find(3);   // 반복자 반환
s.erase(3);
s.empty();
4. stack — 후입선출
- LIFO(Last In First Out), 또는 FILO(First In Last Out).
- 같은 끝에서 삽입하고 삭제한다. 이를 top이라고 부른다.
- 기본 내부 컨테이너는 deque이다.
#include <stack>
using namespace std;

stack<int> st;
st.push(1);
st.push(2);
st.top(); // 2
st.pop(); // 2 삭제, 반환값 없음
st.empty();
st.size();
괄호 검사, DFS, 이전 상태 복구 등에 사용한다.
5. queue — 선입선출
- FIFO(First In First Out).
- 뒤에서 삽입하고 앞에서 삭제한다.
- 앞과 뒤 모두 조회 가능하지만 뒤에서 삭제할 수 없다.
- 기본 내부 컨테이너는 deque이다.
#include <queue>
using namespace std;

queue<int> q;
q.push(1);
q.push(2);
q.front(); // 1
q.back();  // 2
q.pop();   // 1 삭제, 반환값 없음
q.empty();
q.size();
BFS, 작업 대기열 등에 사용한다.
6. deque — 양방향 큐
- 정확한 명칭은 deque(Double-ended queue)이다.
- 앞뒤 삽입 및 삭제가 모두 가능하다.
- 인덱스 접근도 O(1)이다.
- vector와 달리 전체 원소가 연속 메모리에 저장된다는 보장은 없다.
#include <deque>
using namespace std;

deque<int> d;
d.push_front(1);
d.push_back(2);
d.front(); // 1
d.back();  // 2
d[0];      // 1
d.pop_front();
d.pop_back();
앞뒤 삽입 및 삭제는 O(1), 중간 삽입 및 삭제는 O(N)이다.
7. priority_queue — 우선순위 큐
- 삽입 순서가 아니라 우선순위에 따라 원소를 꺼낸다.
- 기본적으로 vector를 내부 컨테이너로 사용하며 힙(Heap) 규칙을 유지한다.
- 전체 원소가 정렬된 것은 아니다.
- 기본은 Max Heap(최댓값 우선)이며 비교 함수로 Min Heap을 구성할 수 있다.
#include <queue>
#include <vector>
#include <functional>
using namespace std;

priority_queue<int> maxHeap;
priority_queue<int, vector<int>, greater<int>> minHeap;

maxHeap.push(3);
maxHeap.push(1);
maxHeap.push(5);
maxHeap.top(); // 5
maxHeap.pop(); // 5 삭제
maxHeap.top(); // 3
- top: O(1), pop: O(log N), push: 분할상환 O(log N) (vector 재할당 시 O(N) 가능).
- 최댓값/최솟값을 반복해서 추출하는 문제 등에 사용한다.
8. list — 이중 연결 리스트
- C#의 LinkedList<T>와 유사하다. C#의 List<T>는 C++ vector에 대응한다.
- 일반적으로 각 노드는 이전 노드 주소, 값, 다음 노드 주소를 가진다.
- 메모리 연속성이 보장되지 않으며 인덱스 접근이 불가능하다.
- 위치를 나타내는 반복자가 이미 있다면 단일 원소 삽입 및 삭제는 O(1)이다. 위치 탐색은 O(N)이다.
#include <list>
#include <iterator>
using namespace std;

list<int> l{1, 2};
l.push_front(0);
l.push_back(3);
l.pop_front();
l.pop_back(); // {1, 2}
l.splice(l.begin(), l, prev(l.end())); // {2, 1}
l.insert(l.begin(), 5);
l.erase(l.begin());
l.sort(); // list 자체의 정렬 멤버 함수
splice()는 노드를 복사하지 않고 연결 관계를 변경한다. 위 단일 노드 이동은 O(1)이다. std::sort()는 임의 접근 반복자를 요구하므로 list에서는 l.sort()를 사용한다.
9. 시간복잡도 비교
자료구조	인덱스 접근	값/Key 검색	주요 삽입	주요 삭제
vector	O(1)	O(N), 정렬 시 O(log N)	뒤: 분할상환 O(1)	뒤: O(1), 중간: O(N)
unordered_map	불가	평균 O(1)	평균 O(1)	평균 O(1)
unordered_set	불가	평균 O(1)	평균 O(1)	평균 O(1)
stack	불가	직접 지원 안 함	O(1)	O(1)
queue	불가	직접 지원 안 함	O(1)	O(1)
deque	O(1)	O(N)	양 끝: O(1)	양 끝: O(1)
priority_queue	불가	top: O(1), 임의 검색 미지원	분할상환 O(log N)	top 삭제: O(log N)
list	불가	O(N)	위치를 알면 O(1)	위치를 알면 O(1)


해시 컨테이너의 최악 시간복잡도는 O(N)이다. stack과 queue는 기본 내부 컨테이너 기준이다. pop(), front(), back(), top() 등은 해당 컨테이너가 비어 있지 않을 때 사용한다.
