# 第3章

* 1. [DC03PE01 计算升序直接插入排序中元素移动的次数](#DC03PE01)
* 2. [DC03PE03 以L.rcd[L.length+1]作为监视哨，改写直接插入排序算法](#DC03PE03)
* 3. [DC03PE06 改进冒泡排序算法](#DC03PE06)
* 4. [DC03PE23 计数排序算法](#DC03PE23)

##  1. <a name='DC03PE01'></a>DC03PE01 计算升序直接插入排序中元素移动的次数
```C
#include "allinclude.h"  //DO NOT edit this line
int conflictsOfInsertSort(RcdSqList* L)
{ 
    int result = 0;
    int i, j;
    for (i = 1; i < L->length; ++i)
    {
        if (L->rcd[i + 1].key < L->rcd[i].key)
        { 
            L->rcd[0] = L->rcd[i + 1];

            j = i + 1;
            do {
                j--;
                L->rcd[j + 1] = L->rcd[j];
                result++;
            } while (L->rcd[0].key < L->rcd[j - 1].key); 
            L->rcd[j] = L->rcd[0];
        }
    }
    return result;
}

// int conflictsOfInsertSort(RcdSqList* L)
// { 
//     int result = 0;
//     int i, j;
//     for (i = 1; i < L->length; ++i)
//     {
//         if (L->rcd[i + 1].key < L->rcd[i].key)
//         { 
//             L->rcd[0] = L->rcd[i + 1];

//             j = i + 1;
//             do {
//                 result++;
//                 j--;
//                 L->rcd[j + 1] = L->rcd[j];
//             } while (L->rcd[0].key < L->rcd[j - 1].key); 
//             L->rcd[j] = L->rcd[0];
//         }
//     }
//     return result;
// }
```

##  2. <a name='DC03PE03'></a>DC03PE03 以L.rcd[L.length+1]作为监视哨，改写直接插入排序算法
```C
#include "allinclude.h"  //DO NOT edit this line
void InsertSort(RcdSqList &L)
{ // Add your code here
  int j;
  for (int i = 2; i <= L.length; i++) {
    if(L.rcd[i].key < L.rcd[i-1].key){
        L.rcd[0].key = L.rcd[i].key;
        for (j = i-1;L.rcd[j].key>L.rcd[0].key; j--) {
            L.rcd[j+1].key = L.rcd[j].key;
        }
        L.rcd[j+1].key = L.rcd[0].key;
    }
  }

}
```

##  3. <a name='DC03PE06'></a>DC03PE06 改进冒泡排序算法
```C
#include "allinclude.h"  //DO NOT edit this line
// void BubbleSort(RcdSqList2 &L) 
// { // Add your code here
//     int change;
//     for (int i = 1; i <= L.length; i++) {
//         for (int j = 2; j <= L.length; j++) {
//             if(GT(L.rcd[j-1],L.rcd[j])){
//                 Swap(L.rcd[j-1],L.rcd[j]);
//             };
//         };
//     };
// }
void BubbleSort(RcdSqList2 &L)
{
    int i = L.length;
    int j;
    int change;

    while (i > 1) {
        change = 0;  // 本趟还没有发生交换

        for (j = 1; j < i; j++) {
            if (GT(L.rcd[j], L.rcd[j + 1])) {
                Swap(L.rcd[j], L.rcd[j + 1]);
                change = j;  // 记录最后一次交换的位置
            }
        }

        i = change;  // 下一趟只比较到 change
    }
}
```

##  4. <a name='DC03PE23'></a>DC03PE23 计数排序算法
```C
#include "allinclude.h"  //DO NOT edit this line
void CountSort(RcdSqList2 &L)  
{ // Add your code here
    int i, j;
    for (i = 1; i < L.length; ++i)
    {
        if (L.rcd[i + 1].key < L.rcd[i].key)
        { 
            L.rcd[0] = L.rcd[i + 1];

            j = i + 1;
            do {
                j--;
                L.rcd[j + 1] = L.rcd[j];
            } while (L.rcd[0].key < L.rcd[j - 1].key); 
            L.rcd[j] = L.rcd[0];
        }
    }
}
```
