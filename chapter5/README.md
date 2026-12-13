# 第5章

* 1. [DC05PE04 根据给定的递归函数，编写递归算法](#DC05PE04)
* 2. [DC05PE05 根据给定的递归函数F(n)编写递归算法](#DC05PE05)
* 3. [DC05PE06 利用递归算法求解平方根](#DC05PE06)
* 4. [DC05PE07 请写出Ackerman函数的递归求解算法](#DC05PE07)
* 5. [DC05PE15 试写出求递归函数F(n)的非递归算法](#DC05PE15)
* 6. [DC05PE16 试写出求解平方根的非递归算法](#DC05PE16)
* 7. [DC05PE20 将给定点元素同色区域的颜色进行置换](#DC05PE20)
* 8. [DC05PE26 求广义表的长度](#DC05PE26)
* 9. [DC05PE30 求广义表的深度](#DC05PE30)
* 10. [DC05PE32 判别两个广义表是否相等](#DC05PE32)
* 11. [DC05PE33 输出广义表中所有原子项及其所在的层次](#DC05PE33)

##  1. <a name='DC05PE04'></a>DC05PE04 根据给定的递归函数，编写递归算法
```C
#include "allinclude.h"  //DO NOT edit this line
int G(int m, int n) 
{  // Add your code here
    if(m<0 || n<0){
        return -1;
    }
    if(m == 0 && n>= 0){
        return 0;
    }
    return G(m-1,2*n)+n;
}
```

##  2. <a name='DC05PE05'></a>DC05PE05 根据给定的递归函数F(n)编写递归算法
```C
#include "allinclude.h"  //DO NOT edit this line
int F(int n) 
{ // Add your code here
    if(n<0){
        return -1;
    }
    if(n == 0){
        return n+1;
    }
    return n*F(n/2);
}
```

##  3. <a name='DC05PE06'></a>DC05PE06 利用递归算法求解平方根
```C
#include "allinclude.h"  //DO NOT edit this line
float Sqrt(float A, float p, float e) 
{  // Add your code here
    if(p*p-A < e && p*p-A > -e){
        return p;
    }
    if(p*p-A >= e || p*p-A <= -e){
        return Sqrt(A,(p+(A/p))/2,e);
    }

}
```

##  4. <a name='DC05PE07'></a>DC05PE07 请写出Ackerman函数的递归求解算法
```C
#include "allinclude.h"  //DO NOT edit this line
int Akm(int m, int n) 
{  // Add your code here
    if(m<0 || n<0){
        return -1;
    }
    if(m == 0){
        return n+1;
    }
    if(m!=0 && n==0){
        return Akm(m-1,1);
    }
    if(m!=0 && n!=0){
        return Akm(m-1,Akm(m,n-1));
    }
}
```

##  5. <a name='DC05PE15'></a>DC05PE15 试写出求递归函数F(n)的非递归算法
```C
#include "allinclude.h"  //DO NOT edit this line
int F(int n) 
{ // Add your code here
    int temp = n;
    int result = 1;
    while(temp!= 0){
        result = result * temp;
        temp = temp/2;
    }
    return result;
}
```

##  6. <a name='DC05PE16'></a>DC05PE16 试写出求解平方根的非递归算法
```C
#include "allinclude.h"  //DO NOT edit this line
float Sqrt(float A, float p, float e) 
{  // Add your code here
    float parameter = p;
    while(parameter*parameter-A >= e || parameter*parameter-A <= -e){
        parameter = (parameter+(A/parameter))/2;
    }
    return parameter;
}
```

##  7. <a name='DC05PE20'></a>DC05PE20 将给定点元素同色区域的颜色进行置换
```C
#include "allinclude.h"  //DO NOT edit this line
void ChangeColorCopy(GTYPE g, int m, int n, char newColor, int i0, int j0,char aimColor) 
{  // Add your code here
    if(i0 > m || i0 < 1){
        return;
    }
    if(j0 > n || j0 < 1){
        return;
    }
    if(g[i0][j0] != aimColor){
        return;
    }
    g[i0][j0] = newColor;
    ChangeColorCopy(g,m,n,newColor,i0-1,j0,aimColor);
    ChangeColorCopy(g,m,n,newColor,i0+1,j0,aimColor);
    ChangeColorCopy(g,m,n,newColor,i0,j0-1,aimColor);
    ChangeColorCopy(g,m,n,newColor,i0,j0+1,aimColor);
}

void ChangeColor(GTYPE g, int m, int n, char c, int i0, int j0) 
{  // Add your code here
    if(i0 > m || i0 < 1){
        return;
    }
    if(j0 > n || j0 < 1){
        return;
    }
    ChangeColorCopy(g,m,n,c,i0,j0,g[i0][j0]);
}
```

##  8. <a name='DC05PE26'></a>DC05PE26 求广义表的长度
```C
#include "allinclude.h"  //DO NOT edit this line
int GListLengthCopy(GList L,int count) 
{   // Add your code here
  if(L->un.ptr.tp == NULL){
    return count;
  }
  return GListLengthCopy(L->un.ptr.tp,count)+1;
}
int GListLength(GList L) 
{   // Add your code here
  if(L == NULL){
    return 0;
  }
  int result = GListLengthCopy(L,1);

  return result;  //Temporary code. Modify it if necessary
}
```

##  9. <a name='DC05PE30'></a>DC05PE30 求广义表的深度
```C
#include "allinclude.h"  //DO NOT edit this line
int GListDepth(GList ls) {
    // 1. 如果是空指针，说明是空表，深度为 1
    if (ls == NULL) {
        return 1;
    }
    
    // 2. 如果是原子节点，它没有深度（或者叫底端），返回 0
    if (ls->tag == ATOM) {
        return 0;
    }
    
    // 3. 如果是子表节点，遍历同层的所有元素，找出最大的深度
    int max_depth = 0;
    GList p = ls;
    
    // 顺着表尾指针 tp 依次遍历同一层的每一个元素
    while (p != NULL) {
        // 递归计算当前元素的表头 hp 的深度
        int current_depth = GListDepth(p->un.ptr.hp);
        
        // 更新最大深度
        if (current_depth > max_depth) {
            max_depth = current_depth;
        }
        
        // 移动到下一个同层元素
        p = p->un.ptr.tp;
    }
    
    // 当前这一层的深度 = 同层最大子深度 + 1（加上当前这一层的括号）
    return max_depth + 1;
}
```

##  10. <a name='DC05PE32'></a>DC05PE32 判别两个广义表是否相等
```C
#include "allinclude.h"  //DO NOT edit this line
Status Equal(GList A, GList B) 
{  // Add your code here
    if(A == NULL && B == NULL){
        return TRUE;
    }
    if(A == NULL || B == NULL){
        return FALSE;
    }
    if(A->tag != B->tag){
        return FALSE;
    }
    if(A->tag == ATOM){
        if(A->un.atom == B->un.atom){
            return TRUE;
        }else {
            return FALSE;
        }
    }
    return Equal(A->un.ptr.hp,B->un.ptr.hp) && Equal(A->un.ptr.tp,B->un.ptr.tp);
}
```

##  11. <a name='DC05PE33'></a>DC05PE33 输出广义表中所有原子项及其所在的层次
```C
#include "allinclude.h"  //DO NOT edit this line
void OutAtom(GList A, int layer, void(*Out2)(char, int)) 
{ // Add your code here
    if(A == NULL){
        return;
    }
    if(A->tag == ATOM){
        Out2(A->un.atom,layer);
        return;
    }
    OutAtom(A->un.ptr.hp,layer+1,Out2);
    OutAtom(A->un.ptr.tp,layer,Out2);
}
```
