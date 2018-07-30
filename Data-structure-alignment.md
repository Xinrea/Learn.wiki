> 以下方法均为GCC扩展方法
### E1 默认
```cpp
struct test {
        char a;
        int b;
};
test t1;
```
`sizeof(t1) = 8`

### E2 \_\_attribute\_\_((packed, aligned(X)))
```cpp
struct __attribute__((packed,aligned(1))) test2{
        char a;
        int b;
};
test2 t2;
```
`sizeof(t2) = 5`

省略`aligned(X)`时，相当于默认X=1

其中`packed`指结构体内部成员按照使结构体空间最小的方式排列

### E3 \#pragma pack(push,X)
```cpp
#pragma pack(push,1)
struct test3 {
        char a;
        int b;
};
#pragma pack(pop)
test3 t3;
```
`sizeof(t3) = 5`

省略`X`时，`pack(push)`操作无效

