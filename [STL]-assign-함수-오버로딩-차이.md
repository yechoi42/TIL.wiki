## assign 함수 오버로딩 차이

**예: std::deque<T,Allocator>::assign**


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

출처: https://en.cppreference.com/w/cpp/container/deque/assign

<br>
<br>

## 역할
- 내용 수정
- 필요하다면 사이즈 수정 


** code **
```
// CPP program to demonstrate
// how to modify vector size
 
#include <bits/stdc++.h>
using namespace std;
 
int main()
{
    vector<int> v;
    v.assign(7, 100);
 
    cout << "Size of first: " << int(v.size()) << '\n';
 
    cout << "Elements are\n";
    for (int i = 0; i < v.size(); i++)
        cout << v[i] << endl;
 
    // modify the elements
    v.assign(v.begin(), v.begin() + 3);
 
    cout << "\nModified VectorElements are\n";
    for (int i = 0; i < v.size(); i++)
        cout << v[i] << endl;
    return 0;
}
```

** output **
```
Size of first: 7
Elements are
100
100
100
100
100
100
100

Modified VectorElements are
100
100
100
```

원래 벡터 사이즈보다 작은 범위를 assign 했을 때, size 감소

출처: https://www.geeksforgeeks.org/vector-assign-in-c-stl/



