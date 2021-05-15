***std::deque<T,Allocator>::assign***


```
void assign( size_type count, const T& value );
```
count만큼 value로 내용을 대체한다.

```
template< class InputIt >
void assign( InputIt first, InputIt last );
```
[first, last) 범위의 값으롤 내용을 대체한다. first, last 중 어느 것이 *this의 이터레이터일 때 behavior는 undefined. 

\* 컨테이너 요소의 모든 이터레이터, 포인터, 레퍼런스는 무효화된다. 

https://en.cppreference.com/w/cpp/container/deque/assign