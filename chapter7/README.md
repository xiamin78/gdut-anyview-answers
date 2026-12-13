# 第7章

* 1. [DC07PE15 试编写算法，对一棵以孩子兄弟链表表示的树统计叶子的个数。](#DC07PE15)
* 2. [DC07PE17 求以孩子兄弟链表表示的树的度。](#DC07PE17)
* 3. [DC07PE22 计算以双亲表示法存储的树的深度。](#DC07PE22)
* 4. [DC07PE24 计算以双亲孩子表示法存储的树的深度](#DC07PE24)
* 5. [DC07PE26 计算以孩子-兄弟链表表示的树的深度](#DC07PE26)
* 6. [DC07PE63 实现并查集带路径压缩的查找操作](#DC07PE63)

##  1. <a name='DC07PE15'></a>DC07PE15 试编写算法，对一棵以孩子兄弟链表表示的树统计叶子的个数。
```C
#include "allinclude.h"  //DO NOT edit this line
// int Leave(CSTree T) 
// {   // Add your code here
//     if(T == NULL){
//         return 0;
//     }
//     if(!T->firstChild){
//         return 1;
//     }
//     int r1 = 0;
//     CSTNode* temp = T->firstChild;
//     while(temp){
//         r1+= Leave(temp);
//         temp = temp->nextSibling;
//     }
//     return r1;
// }

int Leave(CSTree T) 
{   // Add your code here
    if(T == NULL){
        return 0;
    }
    if(T->firstChild == NULL){
        return 1+Leave(T->nextSibling);
    }
    int bro = Leave(T->nextSibling);
    int child = Leave(T->firstChild);
    return bro+child;
}
```

##  2. <a name='DC07PE17'></a>DC07PE17 求以孩子兄弟链表表示的树的度。
```C
#include "allinclude.h"  //DO NOT edit this line
// int Degree(CSTree T)
// {
//     if (T == NULL) {
//         return 0;                       // 空树，度为 0
//     }

//     int count = 0;
//     int max = 0;
//     CSTNode* p = T->firstChild;
//     while(p){
//         count++;
//         int d = Degree(p);
//         if(d>max){
//             max = d;
//         }
//         p = p->nextSibling;
//     }

//     return count>max?count:max;
// }

int Degree(CSTree T)
{
    if(T == NULL)return 0;
    int degree = 0;
    CSTree temp = T->firstChild;
    while(temp != NULL){
        degree++;
        temp = temp->nextSibling;
    }
    int child = Degree(T->firstChild) > degree ? Degree(T->firstChild) : degree;
    int bro = Degree(T->nextSibling) > child ? Degree(T->nextSibling) : child;
    return bro;
}
```

##  3. <a name='DC07PE22'></a>DC07PE22 计算以双亲表示法存储的树的深度。
```C
#include "allinclude.h"  //DO NOT edit this line
// int PTreeDepth(PTree T) 
// {   // Add your code here
//     if(!T.nodes){
//         return 0;
//     }
//     int max= 0;
//     for(int i = 0;i<T.nodeNum;i++){
//         int count = 1;
//         PTNode temp = T.nodes[i]; 
//         while(temp.parent != -1){
//             count++;
//             temp = T.nodes[temp.parent];
//         }
//         if(count > max){
//             max = count;
//         }
//     }
//     return max;
// }

int PTreeDepth(PTree T) 
{   // Add your code here
    if(T.nodes == NULL)return 0;
    int maxDepth = 0;
    for(int i = 0;i<T.nodeNum;i++){
        PTNode temp = T.nodes[i];
        int depth = 1;
        while(temp.parent != -1){
            temp = T.nodes[temp.parent];
            depth++;
        }
        maxDepth = maxDepth > depth ? maxDepth : depth; 
    }
    return maxDepth;
}
```

##  4. <a name='DC07PE24'></a>DC07PE24 计算以双亲孩子表示法存储的树的深度
```C
#include "allinclude.h"  //DO NOT edit this line
// int PCTreeDepth(PCTree T) 
// {    // Add your code here
//     if(!T.nodes){
//         return 0;
//     }
//     int max= 0;
//     for(int i = 0;i<T.n;i++){
//         int count = 1;
//         PCTreeNode temp = T.nodes[i]; 
//         while(temp.parent != -1){
//             count++;
//             temp = T.nodes[temp.parent];
//         }
//         if(count > max){
//             max = count;
//         }
//     }
//     return max;
// }

int PCTreeDepth(PCTree T) 
{    // Add your code here
    if(T.nodes == NULL)return 0;
    int maxDepth = 0;
    for(int i = 0;i<T.n;i++){
        PCTreeNode temp = T.nodes[i];
        int depth = 1;
        while(temp.parent != -1){
            temp = T.nodes[temp.parent];
            depth++;
        }
        maxDepth = maxDepth > depth ? maxDepth : depth; 
    }
    return maxDepth;
}
```

##  5. <a name='DC07PE26'></a>DC07PE26 计算以孩子-兄弟链表表示的树的深度
```C
#include "allinclude.h"  //DO NOT edit this line
// int TreeDepthCopy(CSTree T,int depth){
//     if(!T){
//         return depth-1;
//     }
//     int r1 = TreeDepthCopy(T->firstChild,depth+1);
//     int r2 = TreeDepthCopy(T->nextSibling,depth);
//     return r1>r2?r1:r2;
// }
// int TreeDepth(CSTree T)
// {   // Add your code here
//     if(!T){
//         return 0;
//     }  
//     return TreeDepthCopy(T,1);
// }

int TreeDepth(CSTree T)
{   // Add your code here
    if(T == NULL)return 0;
    int child = TreeDepth(T->firstChild)+1;
    int bro = TreeDepth(T->nextSibling);
    return child > bro ? child: bro;
}
```

##  6. <a name='DC07PE63'></a>DC07PE63 实现并查集带路径压缩的查找操作
```C
#include "allinclude.h"  //DO NOT edit this line
// int find(MFSet S, int i) 
// {   // Add your code here
//     // 应对非法下标
//     if(i<0 || i>S.n){
//         return -1;
//     }
//     int temp = i;
//     while(S.parent[temp] != -1){
//         temp = S.parent[temp];
//     }
//     while(S.parent[i] != -1){
//         int j = i;
//         i = S.parent[i];
//         S.parent[j] = temp;
//     }
//     return temp;
// }

int find(MFSet S, int i) 
{   // Add your code here
    if(i<0){
        return -1;
    }
    int temp = i;
    while(S.parent[temp] != -1){
        temp = S.parent[temp];
    }
    
    int q = i;
    while(S.parent[i] != -1){
        q = S.parent[i];
        S.parent[i] = temp;
        i = q;
    }

    return temp;
}
```
