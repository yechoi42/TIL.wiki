### predicate
조건자, bool 또는 정수값을 리턴하는 함수.

- unary predicate: 하나의 인자를 받으면서 불값을 반환하는 경우
- binary predicate: 이항함수가 불값을 반환하는 경우

예시) `template< class UnaryPredicate > void remove_if( UnaryPredicate p );`
: p(v)의 반환값은 bool이어야 하며, true일 경우 요소를 반환한다. value category에 관계없이 v를 변환해서는 안된다. 그러므로 인자로 T&도 받을 수 없다.

출처: https://en.cppreference.com/w/cpp/container/list/remove 
<br>

### swap
두개 컨테이너의 내용을 바꾼다. 각각 요소에 대해서 이동, 카피, 스왑은 하지 않음. 모든 이터레이터와 레퍼런스는 유효하게 남아있다. 

### splice 
한 컨테이너의 요소를 이동시킨다. 어떤 요소도 복사, 이동되지 않으며, list node의 포이너만 재조정된다. 이터레이터, 레퍼런스는 유효하게 남아있으며, 이동된 요소의 이터레이터도 유효하지만 *this는 이동된 컨테이너를 가리킨다. 
