### std::deque<T,Allocator>::resize
```
void resize( size_type count, T value = T() );
```
count만큼 요소를 가지고 있도록 컨테이너의 사이즈를 조정한다.
현재 사이즈가 count보다 크면, 컨테이너는 첫번째 count 요소만큼 줄어든다.
현재 사이즈가 count보다 작으면, 값은 value로 추가된다.