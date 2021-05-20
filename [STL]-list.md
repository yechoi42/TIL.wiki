### predicate
조건자, bool 또는 정수값을 리턴하는 함수.

- unary predicate: 하나의 인자를 받으면서 불값을 반환하는 경우
- binary predicate: 이항함수가 불값을 반환하는 경우

예시) `template< class UnaryPredicate > void remove_if( UnaryPredicate p );`
: p(v)의 반환값은 bool이어야 하며, true일 경우 요소를 반환한다. value category에 관계없이 v를 변환해서는 안된다. 그러므로 인자로 T&도 받을 수 없다.

출처: https://en.cppreference.com/w/cpp/container/list/remove 
<br>

### assert 함수
디버깅할 때 사용해볼 수 있을 듯

출처: https://blockdmask.tistory.com/286

## list node 활용에 관한 글 
 다른 컨테이너에서는 요소를 직접 이동해야 하는 작업도 리스트는 링크만 재배치하여 아주 간단하게 빠른 속도로 수행할 수 있다. 리스트에는 링크 재배치의 장점을 살릴 수 있는 여러 가지 멤버 함수들이 준비되어 있다.
출처: http://soen.kr/lecture/ccpp/cpp4/40-2-3.htm

### reverse
reverse도 요소들을 거꾸로 재배치하여 일일이 옮길 필요없이 next, prev 링크를 반대로 바꾸기만 하면 된다. 물리적인 이동이 발생하는 것이 아니므로 뒤집는 속도도 굉장히 빠르다
### swap
두개 컨테이너의 내용을 바꾼다. 각각 요소에 대해서 이동, 카피, 스왑은 하지 않음. 모든 이터레이터와 레퍼런스는 유효하게 남아있다. 
리스트끼리 교환하는 swap 함수는 실제로 요소를 교환할 필요없이 리스트끼리 head, tail 정보만 바꾸면 간단하게 구현할 수 있다. 어차피 노드들은 메모리의 아무 곳에나 흩어져 있고 링크에 의해서만 연결되므로 시작점과 끝점의 링크만 수정하면 소속도 쉽게 바뀐다. 설사 리스트의 요소가 백만개를 넘는다 하더라도 불과 두 쌍의 포인터만 교환하면 모든 작업이 완료된다. 

### splice 
한 컨테이너의 요소를 이동시킨다. 어떤 요소도 복사, 이동되지 않으며, list node의 포인터만 재조정된다. 이터레이터, 레퍼런스는 유효하게 남아있으며, 이동된 요소의 이터레이터도 유효하지만 *this는 이동된 컨테이너를 가리킨다. <br>
```
void splice(iterator it, list& x);
void splice(iterator it, list& x, iterator first);
void splice(iterator it, list& x, iterator first, iterator last);
```
사실 전체를 이동시키는 splice(it, x)는 전체 구간을 이동하는 splice(it, x.begin(),x.end())와 동일한 함수라고 할 수 있다. 구간을 이동할 때는 구간의 시작과 끝 주변의 링크들만 조작하면 된다. 중간의 노드는 링크를 조작하지 않아도 같이 따라 갈 것이다.
