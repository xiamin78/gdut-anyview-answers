# 第2章

* 1. [DC02PE03 实现顺序栈的判空操作](#DC02PE03)
* 2. [DC02PE05 实现顺序栈的取栈顶元素操作](#DC02PE05)
* 3. [DC02PE07 实现顺序栈的出栈操作](#DC02PE07)
* 4. [DC02PE11 构建初始容量和扩容增量分别为size和inc的空顺序栈S](#DC02PE11)
* 5. [DC02PE13 实现顺序栈的判空操作](#DC02PE13)
* 6. [DC02PE15 实现顺序栈的入栈操作](#DC02PE15)
* 7. [DC02PE17 实现顺序栈的出栈操作](#DC02PE17)
* 8. [DC02PE19 借助辅助栈，复制顺序栈S1得到S2](#DC02PE19)
* 9. [DC02PE20 数制转换：将十进制数转换为指定进制的数](#DC02PE20)
* 10. [DC02PE21 判断一个括号串中的括号是否匹配](#DC02PE21)
* 11. [DC02PE23 求循环队列的长度](#DC02PE23)
* 12. [DC02PE25 编写入队列和出队列的算法](#DC02PE25)
* 13. [DC02PE27 写出循环队列的入队列和出队列的算法](#DC02PE27)
* 14. [DC02PE32 利用循环队列编写求k阶斐波那契序列中第n+1项fn的算法](#DC02PE32)
* 15. [DC02PE33 比较两个有序顺序表的大小](#DC02PE33)
* 16. [DC02PE35 试写一算法，实现顺序表的就地逆置](#DC02PE35)
* 17. [DC02PE45 试写一算法，求并集A＝A∪B。](#DC02PE45)
* 18. [DC02PE53 试写一算法，实现链栈的判空操作。](#DC02PE53)
* 19. [DC02PE55 试写一算法，实现链栈的取栈顶元素操作](#DC02PE55)
* 20. [DC02PE61 实现链队列的判空操作](#DC02PE61)
* 21. [DC02PE63 实现链队列的求队列长度操作](#DC02PE63)
* 22. [DC02PE68 编写队列初始化、入队列和出队列的算法](#DC02PE68)
* 23. [DC02PE71 实现带头结点单链表的判空操作。](#DC02PE71)
* 24. [DC02PE73 实现带头结点单链表的销毁操作](#DC02PE73)
* 25. [DC02PE75 实现带头结点单链表的清空操作](#DC02PE75)
* 26. [DC02PE77 实现带头结点单链表的求表长度操作](#DC02PE77)
* 27. [DC02PE82 在带头结点单链表L的第i个位置插入e。](#DC02PE82)
* 28. [DC02PE84 在带头结点单链表删除第i元素到e](#DC02PE84)
* 29. [DC02PE86 将带头结点单链表的第i元素起的所有元素移除，并构成一个带头结点的新链表。](#DC02PE86)
* 30. [DC02PE88 试写一算法，在带头结点单链表删除第i元素起的所有元素。](#DC02PE88)
* 31. [DC02PE90 删除带头结点单链表中所有值为x的元素](#DC02PE90)
* 32. [DC02PE91 删除带头结点单链表中所有值小于x的元素](#DC02PE91)
* 33. [DC02PE93 删除双向链表中的重复结点](#DC02PE93)
* 34. [DC02PE94 将一条双向链表逆置](#DC02PE94)
* 35. [DC02PE95 将一条双向循环链表逆置](#DC02PE95)
* 36. [DC02PE97 双向交错遍历一条双向循环链表](#DC02PE97)
* 37. [DC02PE98 判断一条类似链表的结构是否为合法的双向循环链表](#DC02PE98)

##  1. <a name='DC02PE03'></a>DC02PE03 实现顺序栈的判空操作
```C
#include "allinclude.h"  //DO NOT edit this line
Status StackEmpty_Sq(SqStack S) { 
    // Add your code here
        /* 若S是空栈，则返回TRUE；否则返回FALSE */
    return (S.top == 0) ? TRUE : FALSE;
}
```

##  2. <a name='DC02PE05'></a>DC02PE05 实现顺序栈的取栈顶元素操作
```C
#include "allinclude.h"  //DO NOT edit this line
// Status GetTop_Sq(SqStack S, ElemType &e) 
// {// Add your code here
//     if(S.top == 0){
//         return ERROR;
//     };
//     e = S.elem[S.top-1];
//     return OK;
// }

Status GetTop_Sq(SqStack S, ElemType &e) 
{
    if(S.top == 0){
        return ERROR;
    }
    e = S.elem[S.top-1];
    return true;
}
```

##  3. <a name='DC02PE07'></a>DC02PE07 实现顺序栈的出栈操作
```C
#include "allinclude.h"  //DO NOT edit this line
// Status Pop_Sq(SqStack &S, ElemType &e) { 
//     // Add your code here
//     if(S.top == 0){
//         return ERROR;
//     }
//     e = S.elem[S.top-1];
//     S.top--;
//     return OK;
// }

Status Pop_Sq(SqStack &S, ElemType &e) { 
    if(S.top == 0)return ERROR;
    e = S.elem[--S.top];
    return OK; 
}
```

##  4. <a name='DC02PE11'></a>DC02PE11 构建初始容量和扩容增量分别为size和inc的空顺序栈S
```C
#include "allinclude.h"  //DO NOT edit this line
// Status InitStack_Sq2(SqStack2 &S, int size, int inc) { 
//     // Add your code here
//     S.elem = (ElemType *)malloc(size * sizeof(ElemType));
//     if(S.elem ==  NULL || inc <= 0 || size <= 0){
//         return ERROR;
//     }
//     S.top = S.elem;
//     S.size = size;
//     S.increment = inc;

//     return OK;
// }

Status InitStack_Sq2(SqStack2 &S, int size, int inc) { 
    if(size<=0 || inc<= 0)return ERROR;
    S.size = size;
    S.increment = inc;
    S.elem = (ElemType*)malloc(size*sizeof(ElemType));
    S.top = S.elem;
    return OK;
}
```

##  5. <a name='DC02PE13'></a>DC02PE13 实现顺序栈的判空操作
```C
#include "allinclude.h"  //DO NOT edit this line
// Status StackEmpty_Sq2(SqStack2 S) { 
//     // Add your code here
//     if(S.top == S.elem){
//         return TRUE;
//     }else {
//         return FALSE;
//     }
// }

Status StackEmpty_Sq2(SqStack2 S) { 
    if(S.top == S.elem){
        return TRUE;
    }else {
        return FALSE;
    }
}
```

##  6. <a name='DC02PE15'></a>DC02PE15 实现顺序栈的入栈操作
```C
#include "allinclude.h"  //DO NOT edit this line
// Status Push_Sq2(SqStack2 &S, ElemType e) { 
//     // Add your code here
//     if(S.top-S.elem >= S.size){
//         ElemType * newBase = (ElemType*)realloc(S.elem,(S.size+S.increment)*sizeof(ElemType));
//         if(newBase == NULL){
//             return ERROR;
//         }
//         // 更新结构体成员
//         S.elem = newBase;
//         S.top = S.elem+S.size;
//         S.size +=S.increment;
//     }
//     *S.top = e;
//     S.top++;

//     return OK;
// }

Status Push_Sq2(SqStack2 &S, ElemType e) { 
    if(S.top-S.elem >= S.size){
        ElemType* temp = (ElemType*)realloc(S.elem,(S.size+S.increment)*sizeof(ElemType));
        if(temp == NULL)return ERROR;
        S.elem = temp;
        S.top = S.elem+S.size;
        S.size+=S.increment;
    }
    *S.top = e;
    S.top++;
    return OK;
}
```

##  7. <a name='DC02PE17'></a>DC02PE17 实现顺序栈的出栈操作
```C
#include "allinclude.h"  //DO NOT edit this line
// Status Pop_Sq2(SqStack2 &S, ElemType &e) { 
//     // Add your code here
//     if(S.top == S.elem){
//         return ERROR;
//     }
// S.top--;
//     e = *S.top;
    
//     return OK;
// }

Status Pop_Sq2(SqStack2 &S, ElemType &e) { 
    if(S.top == S.elem){
        return ERROR;
    }else {
        e = *(--S.top);
        return OK;
    }
}
```

##  8. <a name='DC02PE19'></a>DC02PE19 借助辅助栈，复制顺序栈S1得到S2
```C
#include "allinclude.h"  //DO NOT edit this line
Status CopyStack_Sq(SqStack S1, SqStack &S2) { 
    // Add your code here
    SqStack Temp;
    ElemType e;
    InitStack_Sq(Temp,S1.size,S1.increment);
    InitStack_Sq(S2, S1.size, S1.increment);
    while(!StackEmpty_Sq(S1)){
        Pop_Sq(S1,e);
        Push_Sq(Temp,e);
    }
    while(!StackEmpty_Sq(Temp)){
        Pop_Sq(Temp,e);
        Push_Sq(S2,e);
    }
    DestroyStack_Sq(Temp);
    return OK;
    
}
```

##  9. <a name='DC02PE20'></a>DC02PE20 数制转换：将十进制数转换为指定进制的数
```C
#include "allinclude.h"
void Conversion(int N, int rd) {
    ElemType temp;
    SqStack Temp;
    InitStack_Sq(Temp,MAXSIZE,INCREMENT);
    while(N > 0){
        temp = N % rd;
        Push_Sq(Temp,temp+'0');
        N=N/rd;
    }
    while(!StackEmpty_Sq(Temp)){
        Pop_Sq(Temp,temp);
        printf("%c",temp);
    }

}
```

##  10. <a name='DC02PE21'></a>DC02PE21 判断一个括号串中的括号是否匹配
```C
#include "allinclude.h"
Status matchBracketSequence(char* exp, int n)
{  // Add your code here
    SqStack T;
    ElemType temp;
    int isMatched = TRUE; // 匹配标志
    InitStack_Sq(T,MAXSIZE,INCREMENT);
    for(int i = 0;i<=n-1;i++){
        if(exp[i] == '{' ||exp[i] == '['|| exp[i] == '('){
            Push_Sq(T,exp[i]);
        }
        if(exp[i] == '}' ||exp[i] == ']'|| exp[i] == ')'){
            if(StackEmpty_Sq(T)){
                isMatched = FALSE;
                break;
            }
            Pop_Sq(T,temp);
            if((exp[i] == '}' && temp != '{') ||
             (exp[i] == ')' && temp != '(') ||
              (exp[i] == ']' && temp != '[')){
                isMatched = FALSE;
                return FALSE;
            }
        }
    }
    if(isMatched && StackEmpty_Sq(T)){
        DestroyStack_Sq(T);
        return TRUE;
    }else {
        return FALSE;
    }
}
```

##  11. <a name='DC02PE23'></a>DC02PE23 求循环队列的长度
```C
#include "allinclude.h"  //DO NOT edit this line
// int QueueLength_Sq(SqQueue Q) { 
//     // Add your code here
// return (Q.rear - Q.front + Q.maxSize) % Q.maxSize;
// }

int QueueLength_Sq(SqQueue Q) { 
    return (Q.rear-Q.front+Q.maxSize)%Q.maxSize;
}
```

##  12. <a name='DC02PE25'></a>DC02PE25 编写入队列和出队列的算法
```C
#include "allinclude.h"  //DO NOT edit this line
// Status EnCQueue(CTagQueue &Q, ElemType x) { 
//     // Add your code here
//     if( Q.tag == 1 && Q.front == Q.rear){
//         // 此时状态为满
//         return ERROR;
//     }
//     // 此时非满
//     Q.elem[Q.rear] = x;
//     Q.rear = (Q.rear + 1) % MAXQSIZE;
//     if(Q.front == Q.rear){
//         Q.tag = 1;
//     }
//     return OK;
// }

// Status DeCQueue(CTagQueue &Q, ElemType &x){
//    // Add your code here
//     if(Q.tag == 0 && Q.front == Q.rear){
//         // 此时状态为空
//         return ERROR;
//     }
//     x = Q.elem[Q.front];
//     Q.front = (Q.front + 1) % MAXQSIZE;
//     return OK;
// }

Status EnCQueue(CTagQueue &Q, ElemType x) { 
    if(Q.front == Q.rear && Q.tag == 1)return ERROR;
    Q.elem[Q.rear] = x;
    Q.rear = (Q.rear+1)%MAXQSIZE;
    if(Q.rear == Q.front)Q.tag = 1;
    return OK;
}

Status DeCQueue(CTagQueue &Q, ElemType &x){
    if(Q.front == Q.rear && Q.tag == 0)return ERROR;
    x = Q.elem[Q.front];
    Q.front = (Q.front+1)%MAXQSIZE;
    if(Q.rear == Q.front)Q.tag = 0;
    return OK;
}
```

##  13. <a name='DC02PE27'></a>DC02PE27 写出循环队列的入队列和出队列的算法
```C
#include "allinclude.h"  //DO NOT edit this line
// Status EnCQueue(CLenQueue &Q, ElemType x) { 
//     // Add your code here
//     if(Q.length == MAXQSIZE){
//         // 此时队列为满
//         return ERROR;
//     }
//     // 此时非满
//     Q.rear = (Q.rear+1)%MAXQSIZE;
//     Q.elem[Q.rear] = x;
//     Q.length++;
//     return OK;
// }

// Status DeCQueue(CLenQueue &Q, ElemType &x){
//     // Add your code here
//     if(Q.length == 0){
//         // 此时为空
//         return ERROR;
//     }
//     Q.length--;
//     x = Q.elem[(Q.rear+MAXQSIZE-Q.length)%MAXQSIZE];
//     return OK;
// }

Status EnCQueue(CLenQueue &Q, ElemType x) { 
    if(Q.length == MAXQSIZE){
        // 满的情况
        return ERROR;
    }
    // 插入
    Q.length++;
    Q.rear = (Q.rear+1)%MAXQSIZE;
    Q.elem[Q.rear%MAXQSIZE] = x;
    return OK;
}

Status DeCQueue(CLenQueue &Q, ElemType &x){
    if(Q.length == 0){
        // 空的情况
        return ERROR;
    }
    // 删除
    Q.length--;
    x = Q.elem[(Q.rear+MAXQSIZE-Q.length)%MAXQSIZE];
    return OK;
}
```

##  14. <a name='DC02PE32'></a>DC02PE32 利用循环队列编写求k阶斐波那契序列中第n+1项fn的算法
```C
#include "allinclude.h"  //DO NOT edit this line
long Fib(int k, int n) { 
    // Add your code here
    if(n<0)return 0;
    if(n<k-1)return 0;
    if(n == k-1)return 1;
    SqQueue Q;
    Q.maxSize = k + 1;
    Q.base = (ElemType*)malloc(Q.maxSize * sizeof(ElemType));
    if(!Q.base)return 0;
    Q.front = Q.rear = 0;
    // 前k个值是0
    for(int i = 0;i<k-1;i++){
        Q.base[Q.rear] = 0;
        Q.rear = (Q.rear+1)%Q.maxSize;
    }
    // 第k个值是1
    Q.base[Q.rear] = 1;
    Q.rear = (Q.rear+1)%Q.maxSize;
    
    long sum = 1;
    long next;
    // 下面从k一直求和到n
    for(int i = k;i<n;i++){
        next = sum;
        
        // 将队头的元素出列
        ElemType out = Q.base[Q.front];
        Q.front = (Q.front+1)%Q.maxSize;

        // 添加队尾的元素
        Q.base[Q.rear] = next;
        Q.rear = (Q.rear+Q.maxSize+1)%Q.maxSize;

        sum = sum + next - out;
    }

    return sum;
}
```

##  15. <a name='DC02PE33'></a>DC02PE33 比较两个有序顺序表的大小
```C
#include "allinclude.h"  //DO NOT edit this line
char Compare(SqList A, SqList B) 
{ // Add your code here
    int max = A.length > B.length ? A.length : B.length; 
    for (int i = 0; i <max ; i++) {
        if(A.elem[i] > B.elem[i]){
            return '>';
        }else if(A.elem[i] < B.elem[i]){
            return '<';
        }else {
            continue;
        }
    }
    return '=';
}
```

##  16. <a name='DC02PE35'></a>DC02PE35 试写一算法，实现顺序表的就地逆置
```C
#include "allinclude.h"  //DO NOT edit this line
void Inverse(SqList &L) 
{ // Add your code here
    // 头和尾
   int i = 0;
   int j = L.length-1;
   ElemType temp; // 用于交换变量
    while(i<j){
        temp = L.elem[i];
        L.elem[i] = L.elem[j];
        L.elem[j] = temp;
        i++;
        j--;
    }
}
```

##  17. <a name='DC02PE45'></a>DC02PE45 试写一算法，求并集A＝A∪B。
```C
#include "allinclude.h"  //DO NOT edit this line
void Union(SqList &La, List Lb)
{     // Add your code here
    int lenb = ListLength_Sq(Lb);
    ElemType temp;
    for (int i = 1; i <= lenb; i++) {
        GetElem_Sq(Lb,i,temp);
        if(Search_Sq(La,temp) != -1){
            continue;
        }
        Append_Sq(La,temp);
    }

}
```

##  18. <a name='DC02PE53'></a>DC02PE53 试写一算法，实现链栈的判空操作。
```C
#include "allinclude.h"  //DO NOT edit this line
// Status StackEmpty_L(LStack S) 
// {    // Add your code here
//     if(S == NULL){
//         return TRUE;
//     }else {
//         return FALSE;
//     }
// }

Status StackEmpty_L(LStack S) 
{    // Add your code here
    if(S == NULL){
        return true;
    }else {
        return false;
    }
}
```

##  19. <a name='DC02PE55'></a>DC02PE55 试写一算法，实现链栈的取栈顶元素操作
```C
#include "allinclude.h"  //DO NOT edit this line
// Status GetTop_L(LStack S, ElemType &e) 
// {    // Add your code here
//     if(S == NULL){
//         return ERROR;
//     }else {
//         e = S->data;
//         return OK;
//     }
// }

Status GetTop_L(LStack S, ElemType &e) 
{    // Add your code here
    if(S == NULL){
        return ERROR;
    }else {
        e = S->data;
        S = S->next;
        return OK;
    }
}
```

##  20. <a name='DC02PE61'></a>DC02PE61 实现链队列的判空操作
```C
#include "allinclude.h"  //DO NOT edit this line
// Status QueueEmpty_LQ(LQueue Q)
// {    // Add your code here
//     if(Q.front == Q.rear && Q.front == NULL){
//         return TRUE;
//     }else {
//         return FALSE;
//     }
// }

Status QueueEmpty_LQ(LQueue Q)
{    // Add your code here
    if(Q.front == Q.rear && Q.front == NULL){
        return TRUE;
    }else {
        return FALSE;
    }
}
```

##  21. <a name='DC02PE63'></a>DC02PE63 实现链队列的求队列长度操作
```C
#include "allinclude.h"  //DO NOT edit this line
// int QueueLength_LQ(LQueue Q) 
// {   // Add your code here
//     ElemType count = 0;
//     QueuePtr temp = Q.front;
//     while(temp != NULL){
//         temp = temp->next;
//         count++;
//     }
//     return count;
// }

int QueueLength_LQ(LQueue Q) 
{   // Add your code here
    LQNode* temp = Q.front;
    int count = 0;
    while(temp != NULL){
        temp = temp->next;
        count++;
    }
    return count;
}
```

##  22. <a name='DC02PE68'></a>DC02PE68 编写队列初始化、入队列和出队列的算法
```C
#include "allinclude.h"  //DO NOT edit this line
Status InitCLQueue(CLQueue &rear) 
{
    //创建一个只有一个元素（头结点）的链表
    CLQueue p=(CLQueue)malloc(sizeof(CLQNode));
    if (p == NULL)
    {
        return ERROR;
    }

    p->next=p;
    p->data=0;
    rear=p;

    return OK;
} 

Status EnCLQueue(CLQueue &rear, ElemType x)
{   
    CLQueue p=(CLQueue)malloc(sizeof(CLQNode));
    if (p == NULL)
    {
        return ERROR;
    }
    
    p->data=x;
    //插入到链表中
    p->next=rear->next;
    rear->next=p;
    //修改队尾节点指针
    rear=p;
    
    return OK;
}

Status DeCLQueue(CLQueue &rear, ElemType &x)
{    
    if(rear->next==rear)//若相等说明只有一个元素（头节点）
      return ERROR;
    CLQueue pBegin=rear->next;//指向头节点
    x=pBegin->next->data;
    pBegin->next=pBegin->next->next;
    return OK;
}
```

##  23. <a name='DC02PE71'></a>DC02PE71 实现带头结点单链表的判空操作。
```C
#include "allinclude.h"  //DO NOT edit this line
// Status ListEmpty_L(LinkList L) 
// {    // Add your code here
//     if(L->next == NULL){
//         return TRUE;
//     }else {
//         return FALSE;
//     }
// }

Status ListEmpty_L(LinkList L) 
{    // Add your code here
    if(L->next == NULL){
        return TRUE;
    }else {
        return FALSE;
    }
}
```

##  24. <a name='DC02PE73'></a>DC02PE73 实现带头结点单链表的销毁操作
```C
#include "allinclude.h"  //DO NOT edit this line
// Status DestroyList_L(LinkList &L) 
// {    // Add your code here
//     LinkList p = L;
//     LinkList q;
//     while(p){
//         q = p->next;
//         free(p);
//         p = q;
//     }
//     L = NULL;
//     return OK;
// }

Status DestroyList_L(LinkList &L) 
{    // Add your code here
    LinkList temp1 = L;
    LinkList temp2 = L;
    while(temp1 != NULL){
        temp2 = temp1->next;
        free(temp1);
        temp1 = temp2;
    }
    L = NULL;
    return OK;
}
```

##  25. <a name='DC02PE75'></a>DC02PE75 实现带头结点单链表的清空操作
```C
#include "allinclude.h"  //DO NOT edit this line
// Status ClearList_L(LinkList &L)
// {    // Add your code here
//     if(L == NULL){
//         return ERROR;
//     }else if(L->next == NULL){
//         return OK;
//     }
//     LinkList p = L->next;
//     LinkList q;
//     while(p){
//         q = p->next;
//         free(p);
//         p = q;
//     }
//     L->next = NULL;
//     return OK;
// }

Status ClearList_L(LinkList &L)
{    // Add your code here
    if(L == NULL){
        return ERROR;
    }
    LinkList temp1 = L->next;
    LinkList temp2 = L->next;
    while(temp1!=NULL){
        temp2 = temp1->next;
        free(temp1);
        temp1 = temp2;
    }
    L->next = NULL;
    return OK;
}
```

##  26. <a name='DC02PE77'></a>DC02PE77 实现带头结点单链表的求表长度操作
```C
#include "allinclude.h"  //DO NOT edit this line
// int ListLength_L(LinkList L) 
// {   // Add your code here
//     if(L== NULL){
//         return -1;
//     }else {
//         LinkList temp = L;
//         ElemType count;
//         while(temp->next){
//             temp = temp->next;
//             count++;
//         }
//         return count;
//     }
// }

int ListLength_L(LinkList L) 
{   // Add your code here
    if(L == NULL){
        return -1;
    }else {
        ElemType count;
        LinkList temp = L;
        while(temp != NULL){
            temp = temp->next;
            count++;
        }
        return count-1;
    }
}
```

##  27. <a name='DC02PE82'></a>DC02PE82 在带头结点单链表L的第i个位置插入e。
```C
#include "allinclude.h"  //DO NOT edit this line
// Status Insert_L(LinkList L, int i, ElemType e) 
// {   // Add your code here
//     if(i<1){
//         return ERROR;
//     }else {
//         // 我们先来找一下第i-1个位置
//         LinkList position = L;
//         for (int j = 1; j < i; j++) {
//             position = position->next;
//             if(position == NULL){
//                 return ERROR;
//             }
//         };
//         // 创建新节点
//         LinkList n = (LinkList)malloc(sizeof(LNode));
//         n->data = e;
//         n->next = position->next;
//         position->next = n;

//         return OK;
//     }
// }

Status Insert_L(LinkList L, int i, ElemType e) 
{   // Add your code here
    if(i<=0)return ERROR;
    LinkList temp = L;
    int count = 0;
    while(count != i){
        if(temp == NULL)return ERROR;
        temp = temp->next;
        count++;
    }
    LinkList newItem = (LinkList)malloc(sizeof(LNode));
    newItem->data = e;
    newItem->next = temp->next;
    temp->next = newItem;
    return OK;
}
```

##  28. <a name='DC02PE84'></a>DC02PE84 在带头结点单链表删除第i元素到e
```C
#include "allinclude.h"  //DO NOT edit this line
// Status Delete_L(LinkList L, int i, ElemType &e) 
// {   // Add your code here
//     if(i<=0){
//         return ERROR;
//     }else {
//         // 我们先来找一下第i-1个位置
//         LinkList position = L;
//         for (int j = 1; j < i; j++) {
//             if(position->next == NULL){
//                 return ERROR;
//             }
//             position = position->next;
//         };
//         // 删除节点
//         if(position->next == NULL){
//             // 这里是在预防for循环一次都没有
//             return ERROR;   
//         }
//         LinkList temp = position->next;
//         position->next = temp->next;
//         e = temp->data;
//         free(temp);

//         return OK;
//     }
// }

Status Delete_L(LinkList L, int i, ElemType &e) 
{   // Add your code here
    if(L == NULL){
        return ERROR;
    }
    if(i<1){
        return ERROR;
    }
    LinkList temp = L;
    int count = 0;
    while(count != i-1){
        if(temp == NULL)return ERROR;
        temp = temp->next;
        count++;
    }
    if(temp == NULL || temp->next == NULL)return ERROR;
    LinkList delItem = temp->next;
    temp->next = delItem->next;
    e = delItem->data;
    free(delItem);
    return OK;
}
```

##  29. <a name='DC02PE86'></a>DC02PE86 将带头结点单链表的第i元素起的所有元素移除，并构成一个带头结点的新链表。
```C
#include "allinclude.h"  //DO NOT edit this line
Status Split_L(LinkList L, LinkList &Li, int i)
{   // Add your code here
    if(i<=0){
        return ERROR;
    }else {
        // 我们先来找一下第i-1个位置
        LinkList position = L;
        for (int j = 1; j < i; j++) {
            if(position->next == NULL){
                Li = NULL;
                return ERROR;
            }
            position = position->next;
        };
        // 删除节点
        if(position->next == NULL){
            // 这里是在预防for循环一次都没有
            Li = NULL;
            return ERROR;   
        }
        Li = (LinkList)malloc(sizeof(LNode));
        // 这里我们其实整段迁移就好了，没必要一个一个迁移
        Li->next = position->next;
        position->next = NULL;
        return OK;
    }    
}
```

##  30. <a name='DC02PE88'></a>DC02PE88 试写一算法，在带头结点单链表删除第i元素起的所有元素。
```C
#include "allinclude.h"  //DO NOT edit this line
Status Cut_L(LinkList L, int i)
{   // Add your code here
        if(i<=0){
        return ERROR;
    }else {
        // 我们先来找一下第i-1个位置
        LinkList position = L;
        for (int j = 1; j < i; j++) {
            if(position->next == NULL){
                return ERROR;
            }
            position = position->next;
        };
        // 删除节点
        if(position->next == NULL){
            // 这里是在预防for循环一次都没有
            return ERROR;   
        }
        LinkList temp;
        while(position->next){
            temp = position->next;
            position->next = temp->next;
            free(temp);
        }
        return OK;
    }    

}
```

##  31. <a name='DC02PE90'></a>DC02PE90 删除带头结点单链表中所有值为x的元素
```C
#include "allinclude.h"  //DO NOT edit this line
Status DeleteX_L(LinkList L, ElemType x)  
{   // Add your code here
    // LinkList temp1 = L;
    // LinkList temp2;
    // ElemType count = 0;
    // while(temp1->next){
    //     temp2 = temp1->next;
    //     if(temp2->data == x){
    //         temp1->next = temp2 == NULL ? NULL :temp2->next;
    //         LinkList t = temp2;
    //         temp2 = temp2->next;
    //         count++;
    //         free(t);
    //     }
    //     temp1 = temp2;
    // }
    // return count;

 
    LinkList pre = L;          // 前驱节点，初始指向头结点
    LinkList p = L->next;      // 当前节点，初始指向第一个数据节点
    int count = 0;             // 删除计数

    while (p != NULL) {
        if (p->data == x) {
            pre->next = p->next;   // 前驱跳过当前节点
            LinkList t = p;
            p = p->next;           // p 指向下一个待检查节点
            free(t);               // 释放被删节点
            count++;
        } else {
            pre = p;               // 前驱后移
            p = p->next;           // 当前后移
        }
    }
    return count;
}
```

##  32. <a name='DC02PE91'></a>DC02PE91 删除带头结点单链表中所有值小于x的元素
```C
#include "allinclude.h"  //DO NOT edit this line
Status DeleteSome_L(LinkList L, ElemType x)  
{   // Add your code here
    LinkList pre = L;
    LinkList p = L->next;
    int count = 0;
    while(p){
        if(p->data < x){
            pre->next = p->next;
            LinkList t=  p;
            p = p->next;
            count++;
            free(t);
        }else {
            pre = p;
            p= p->next;
        }
    }
    return count;
}
```

##  33. <a name='DC02PE93'></a>DC02PE93 删除双向链表中的重复结点
```C
#include "allinclude.h"  //DO NOT edit this line
DuLinkList runAll(DuLinkList temp)
{
    ElemType data = temp->next->data;
    DuLinkList pre = temp;
    DuLinkList p = temp->next;
    while(p){
        if(p->data = data && p != temp->next){
            pre->next = p->next;
            DuLinkList t = p;
            p = p->next;
            if (p != NULL) {
               p->prior = pre;
            }
            free(t);
        }else {
            pre = p;
            p = p->next;
        }
    }
    return temp;
}

DuLinkList delDuplicateDuLNodes(DuLinkList L)
{   // Add your code here
    // if(L == NULL){
    //     return L;
    // }
    // if(L->next == NULL){
    //     return L;
    // }
    // DuLinkList temp1 = L;
    // while(temp1->next){
    //     runAll(temp1);
    //     temp1 = temp1->next;
    // }
    // return L;

    if (L == NULL) return NULL;
    DuLinkList p = L->next;          // 从第一个数据结点开始
    while (p != NULL) {
        DuLinkList q = p->next;      // 从 p 的后继开始查找重复
        while (q != NULL) {
            if (q->data == p->data) {
                // 删除 q
                DuLinkList temp = q;
                q->prior->next = q->next;          // 前驱的 next 跳过 q
                if (q->next != NULL) {
                    q->next->prior = q->prior;     // 后继的 prior 指向 q 的前驱
                }
                q = q->next;                       // q 指向下一个待检查结点
                free(temp);
            } else {
                q = q->next;
            }
        }
        p = p->next;
    }
    return L;

}
```

##  34. <a name='DC02PE94'></a>DC02PE94 将一条双向链表逆置
```C
#include "allinclude.h"  //DO NOT edit this line
// void reverseDuLinkList(DuLinkList L)
// {   // Add your code here
//     if(L == NULL){
//         return;
//     }
//     DuLinkList temp = L->next;
//     L->data = NULL;
//     L->next = NULL;
//     while(temp != NULL){
//         // 第一步，取
//         DuLinkList last = temp;
//         temp = temp->next;
//         // 第二步，插
//             last->next = L->next;
//             last->prior = L;
//             L->next = last;
//         if(last->next != NULL){
//             last->next->prior = last;
//         };
//     };
// }

void reverseDuLinkList(DuLinkList L)
{   // Add your code here
    if(L == NULL){
        return;
    }
    DuLinkList temp = L->next;
    L->next = NULL;
    L->prior = NULL;
    DuLinkList next;

    while(temp != NULL){
        // 1，取
        next = temp->next;
        // 2，接
        if(L->next == NULL){
            L->next = temp;
            temp->next = NULL;
            temp->prior = L;
            temp = next;
            continue;
        }
        temp->next = L->next;
        temp->prior = L;
        L->next = temp;
        temp->next->prior = temp;

        temp = next;
    }
}
```

##  35. <a name='DC02PE95'></a>DC02PE95 将一条双向循环链表逆置
```C
#include "allinclude.h"  //DO NOT edit this line
// void reverseDuCirLinkList(DuCirLinkList L)
// {   // Add your code here
//     if(L == NULL){
//         return;
//     }
//     DuLinkList temp = L->next;
//     int flag = FALSE;

//     // 设置最后一个节点
//     L->prior->next = NULL;
    
//     L->next = NULL;
//     while(temp != NULL){
//         // 第一步，取
//         DuLinkList last = temp;
//         temp = temp->next;
//         // 第二步，插
//             last->next = L->next;
//             last->prior = L;
//             L->next = last;
//         if(last->next != NULL){
//             last->next->prior = last;
//         };
//         // 我们要让第一个指向L以及L->prior指向第一个
//         if(flag == FALSE){
//             last->next = L;
//             L->prior = last;
//             flag = TRUE;
//         }
//     };
// }

void reverseDuCirLinkList(DuCirLinkList L)
{   // Add your code here
    if(L == NULL)return;
    DuCirLinkList temp = L->next;
    DuCirLinkList next = L->next;
    L->next = L;
    L->prior = L;
    while(temp != L){
        next = temp->next;
        temp->next = L->next;
        temp->prior = L;
        L->next = temp;
        temp->next->prior = temp;
        temp = next;
    }
}
```

##  36. <a name='DC02PE97'></a>DC02PE97 双向交错遍历一条双向循环链表
```C
#include "allinclude.h"  //DO NOT edit this line
void InterleavedTravelDuCirLinkList(DuCirLinkList L, DuLNode* p)
{   // Add your code here
    // DuCirLinkList temp1 = p->prior;
    // DuCirLinkList temp2 = p->next;   
    // while(1){
    //     if(temp2 == L){
    //         temp2 = temp2->next;
    //     }
    //     printf("%c",temp2->data);

    //     if(temp1 == L){
    //         temp1 = temp1->prior;
    //     }
    //     printf("%c",temp1->data);
    //     temp1 = temp1->prior;
    //     temp2 = temp2->next;
    //     if(temp1->next == temp2 || temp1->prior == temp2){
    //         break;
    //     }
    //     if(temp1 == temp2){
    //         break;
    //     }
    // }
    // if(p != L){
    //     printf("%c",p->data);
    // }

    if (L == NULL || p == NULL) return;
    if (L->next == L) return;  // 空链表

    DuLNode *r = p->next;      // 向右（next 方向）的指针
    DuLNode *l = p->prior;     // 向左（prior 方向）的指针

    while (1) {
        // 处理右指针：跳过可能出现的头结点 L
        while (r == L) r = r->next;
        // 如果右指针与左指针相遇或交叉，则结束
        if (r == l || r->prior == l || l->next == r) {
            if (r == l && r != p && r != L) {
                printf("%c", r->data);
            }
            break;
        }
        printf("%c", r->data);
        r = r->next;

        // 处理左指针：跳过头结点 L（沿 prior 方向）
        while (l == L) l = l->prior;
        if (l == r || l->next == r || r->prior == l) {
            if (l == r && l != p && l != L) {
                printf("%c", l->data);
            }
            break;
        }
        printf("%c", l->data);
        l = l->prior;
    }

    // 最后打印起点 p（如果 p 不是头结点）
    if (p != L) {
        printf("%c", p->data);
    }
}
















        //    (temp1->next != temp2) && (temp1->prior != temp2) && (temp1 != temp2) && (temp1->next != L && temp2->prior != L && p != L)
```

##  37. <a name='DC02PE98'></a>DC02PE98 判断一条类似链表的结构是否为合法的双向循环链表
```C
#include "allinclude.h"  //DO NOT edit this line
Status isLeagalDuCirLinkList(DuCirLinkList L)
{   // Add your code here
    // 链表是否为空检查
    if(L == NULL){
        return TRUE;
    }
    // 第一个节点是否为空
    if(L->next == NULL || L->prior == NULL){
        return FALSE;
    }
    if (L->next == L && L->prior == L) {
        return TRUE;  // 没有数据结点，合法
    }
       int seen[256] = {0};
    DuCirLinkList head = L;    
    DuCirLinkList pre = L;
    DuCirLinkList temp = L->next;
    while(temp != head){
        // data 唯一性检查
        unsigned char ch = (unsigned char)temp->data;
        if (seen[ch]) {
            return FALSE;  // 字符重复
        }
        seen[ch] = 1;
        // 不为空检查
        if(temp == NULL || temp->next == NULL || temp->prior == NULL){
            return FALSE;  
        }
        // 链表连接完整性检查
        if(temp->prior != pre){
            return FALSE;
        }
        if (temp->next->prior != temp) {
            return FALSE;
        }
        // 传递节点
        pre = pre->next;
        temp = temp->next;
    }
    // temp = head->prior;
    // while(temp != head){
    //     temp = temp->prior;
    // }
    return TRUE;


}
```
