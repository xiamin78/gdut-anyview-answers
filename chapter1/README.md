# 第1章

* 1. [DC01PE03e 交换两个整型变量的值](#DC01PE03e)
* 2. [DC01PE06 将三个整数按升序重新排列](#DC01PE06)
* 3. [DC01PE08 求一元多项式的值](#DC01PE08)
* 4. [DC01PE11 求k阶裴波那契序列的第m项的值](#DC01PE11)
* 5. [DC01PE18 计算i!×2^i的值](#DC01PE18)
* 6. [DC01PE20 按照特定顺序打印“学生”结构体数组中所有学生的姓名](#DC01PE20)
* 7. [DC01PE21 查找学生结构体数组中的最高成绩](#DC01PE21)
* 8. [DC01PE22 打印“学生”结构体数组中第一个最高成绩学生的姓名和成绩](#DC01PE22)
* 9. [DC01PE23 打印“学生”结构体数组中最后一个最高成绩学生的姓名和成绩](#DC01PE23)
* 10. [DC01PE25e 函数指针的定义与使用](#DC01PE25e)
* 11. [DC01PE26e 函数指针作为函数的参数](#DC01PE26e)
* 12. [DC01PE30 将结构体中的字符串逆序放置](#DC01PE30)
* 13. [DC01PE49 由一维数组构建一个序列](#DC01PE49)
* 14. [DC01PE61 构建一个值为x的结点](#DC01PE61)
* 15. [DC01PE63 构建长度为2且两个结点的值依次为x和y的链表](#DC01PE63)
* 16. [DC01PE65 构建长度为2的升序链表](#DC01PE65)

##  1. <a name='DC01PE03e'></a>DC01PE03e 交换两个整型变量的值
```C
#include "allinclude.h"  //DO NOT edit this line
int main()
{
	int a, b;

	//第1种交换a和b的值的方法：借助第三方变量
	printf("第1种交换a和b的值的方法：\n", a, b);
	a = 8;
	b = 10;
	printf("交换前：a = %d, b = %d\n", a, b);
	printf("%d %d before\n",a,b);

	int c = b;
	b = a;
	a = c;
	printf("交换后：a = %d, b = %d\n\n", a, b);
	printf("%d %d after\n",a,b);

	//第2种交换a和b的值的方法：算术运算（1）
	printf("第2种交换a和b的值的方法：\n", a, b);
	a = 8;
	b = 10;
	printf("交换前：a = %d, b = %d\n", a, b);

	a = b - a;
	b = b - a;
	a = a + b;
	printf("交换后：a = %d, b = %d\n\n", a, b);

	//第3种交换a和b的值的方法：算术运算（2）
	printf("第3种交换a和b的值的方法：\n", a, b);
	a = 8;
	b = 10;
	printf("交换前：a = %d, b = %d\n", a, b);

	a = a + b;
	b = a - b;
	a = a - b;
	printf("交换后：a = %d, b = %d\n\n", a, b);

	//第4种交换a和b的值的方法：异或运算
	printf("第4种交换a和b的值的方法：\n", a, b);
	a = 8;
	b = 10;
	printf("交换前：a = %d, b = %d\n", a, b);

	a = a ^ b;
	b = a ^ b;
	a = a ^ b;
	printf("交换后：a = %d, b = %d\n", a, b);

	//第5种交换a和b的值的方法：隐式赋值
	printf("第5种交换a和b的值的方法：\n", a, b);
	a = 8;
	b = 10;

	b = (a + b) - (a = b);
	printf("交换后：a = %d, b = %d\n", a, b);

	return 0;
}
```

##  2. <a name='DC01PE06'></a>DC01PE06 将三个整数按升序重新排列
```C
#include "allinclude.h"  //DO NOT edit this line
void swap(int &a, int &b){
    int temp = a;
    a = b;
    b = temp;
}

void Descend(int &a, int &b, int &c)  // 通过交换，令 a >= b >= c
{   // Add your code here
    // 先将a换为三者中最大的
    if(a<b){
        swap(a,b);
    }
    if(a<c){
        swap(a,c);
    }
    if(b<c){
        swap(b,c);
    }


}
```

##  3. <a name='DC01PE08'></a>DC01PE08 求一元多项式的值
```C
#include "allinclude.h"  //DO NOT edit this line
#include <stdio.h>

float Polynomial(int n, int a[], float x0)
{
    float res = a[n];
    for(int i = n - 1; i >= 0; i--)
    {
        res = res * x0 + a[i];
    }
    return res;
}
```

##  4. <a name='DC01PE11'></a>DC01PE11 求k阶裴波那契序列的第m项的值
```C
#include "allinclude.h"  //DO NOT edit this line

    Status Fibonacci(int k, int m, int &f)
{
    if(k<2 || m<0) return ERROR;
    if(m <= k-2) { f=0; return OK; }
    if(m == k-1) { f=1; return OK; }

    int *buf = new int[k];
    // 初始化：0,0,...,1 共k个元素
    for(int i=0;i<k-1;i++) buf[i]=0;
    buf[k-1]=1;

    int val;
    for(int n = k; n <= m; n++){
        int sum = 0;
        for(int i=0;i<k;i++) sum += buf[i];
        val = sum;
        // 整体左移，丢弃最旧的，把新值放到末尾
        for(int i=0;i<k-1;i++) buf[i]=buf[i+1];
        buf[k-1] = val;
    }
    f = val;
    delete[] buf;
    return OK;
}
```

##  5. <a name='DC01PE18'></a>DC01PE18 计算i!×2^i的值
```C
#include "allinclude.h"  //DO NOT edit this line
Status Series(int a[], int n) { 
    // Add your code here
    if(n<1){
        return ERROR;
    }
    int temp = 0;
    for (int i = n; i>=1; i--){
        int part1 = 1;
        int part2 = 1;
        for(int j = 1; j<=i; j++){
            part1 = part1*j;
            part2 = part2*2;
        }
        int result = part1 * part2;
        if(result > MAXINT){
            return EOVERFLOW;
        }
        a[i-1] = result;
    }
    return OK;
}
```

##  6. <a name='DC01PE20'></a>DC01PE20 按照特定顺序打印“学生”结构体数组中所有学生的姓名
```C
#include "allinclude.h"
void printName(stuType student[], int index[], int n)
{  // Add your code here
    for (int i = 0; i<=n-1; i++){
        printf("%s\n",student[index[i]].name);
    }
}
```

##  7. <a name='DC01PE21'></a>DC01PE21 查找学生结构体数组中的最高成绩
```C
#include "allinclude.h"
float max(float a,float b){
    if(a>=b){
        return a;
    }else {
        return b;
    }
}

float highestScore(stuType *student[], int n)
/* 返回最高成绩  */
{  // Add your code here
    float result = student[0]->score;
    for (int i = 1; i<=n-1; i++){
        result = max(result,student[i]->score);
    }
    return result;
}
```

##  8. <a name='DC01PE22'></a>DC01PE22 打印“学生”结构体数组中第一个最高成绩学生的姓名和成绩
```C
#include "allinclude.h"
void printFirstName_HighestScore(stuType* student[], int n)
{  // Add your code here
    int i = 0;
    float a = 0;
    int b = 0;
    for (1; 1; 1) {
        if (a < student[i]->score) {
            a = student[i]->score;
            b = i;
        }
        if (i < n - 1) {
            i++;
        }
        else {
            for (int c = 0; c < 4; c++) {
                printf("%c", student[b]->name[c]);
            }
            printf("\n");
            printf("%.2f\n", student[b]->score);
            return;
        }
    }
}
```

##  9. <a name='DC01PE23'></a>DC01PE23 打印“学生”结构体数组中最后一个最高成绩学生的姓名和成绩
```C
#include "allinclude.h"
void printLastName_HighestScore(stuType *student[], int n)
{  // Add your code here
int i = 0;         // i：数组下标，从第0位学生开始遍历
    float a = 0;       // a：保存当前找到的最高分，初始为0
    int b = 0;         // b：记录最高分学生的数组下标，初始0

    for (1; 1; 1) {    // for(;;) 等价无限死循环，三个表达式都写1恒为真
        // 如果当前学生分数 > 当前记录最高分a
        if (a <= student[i]->score) {
            a = student[i]->score;   // 更新最高分a为此学生分数
            b = i;                   // 记录这个最高分的下标i存入b
        }

        if (i < n - 1) {  // 如果还没遍历到最后一个元素
            i++;          // 下标+1，看下一个学生
        }
        else {            // i == n‑1，已经访问完最后一个学生，遍历结束
            // 打印最高分学生的name：name[4]，逐个字符输出
            for (int c = 0; c < 4; c++) {
                printf("%c", student[b]->name[c]);
            }
            printf("\n");
            printf("%.2f\n", student[b]->score); //打印最高分，保留2位小数
            return;       //函数结束返回
        }
    


}
}
```

##  10. <a name='DC01PE25e'></a>DC01PE25e 函数指针的定义与使用
```C
#include "allinclude.h"  //DO NOT edit this line
void A() {
	printf("X\n");
}
void B() {
	printf("Y\n");
}


int main()
{
	void (*funcp)(); //定义函数指针

	funcp = A;
	(*funcp)(); // 实际上调用了A( );

	funcp = B;
	(*funcp)(); // 实际上调用了B( );

	return 0;
}
```

##  11. <a name='DC01PE26e'></a>DC01PE26e 函数指针作为函数的参数
```C
#include "allinclude.h"  //DO NOT edit this line
void hello() 
{ 
	printf("Hello world!\n"); 
}

void runFun(void (*pFun)()) 
{
	pFun();  //函数指针;
}


int main()
{
	runFun(hello);  //hello是实际要调用的函数

	return 0;
}
```

##  12. <a name='DC01PE30'></a>DC01PE30 将结构体中的字符串逆序放置
```C
#include "allinclude.h"
// StrSequence* reverseStr(StrSequence* strSeq)
// /*返回一个结构体，该结构体将strSeq中的字符串逆序存放*/
// {  // Add your code here

//     // 1. 给新的串结构体分配内存
//     StrSequence* a = (StrSequence* )malloc(sizeof(StrSequence));

//     // 2. 给新串的字符数组elem分配空间，长度为原串长度+1
//     a->elem = (ElemType*)malloc((strSeq->length+1) * sizeof(ElemType));

//     //3.循环：把原串字符逆序拷贝到新串
//     for (int i = 0; i < strSeq->length; i++) {
//         //原串下标i → 新串下标： length‑i‑1
//         *(a->elem + strSeq->length - i - 1) = *(strSeq->elem + i);
//     }
//     a->length = strSeq->length;
//     //返回逆序后的新串
//     return a;


// }

// StrSequence* reverseStr(StrSequence* strSeq)
// {
//     StrSequence* a = (StrSequence*)malloc(sizeof(StrSequence));
//     a->elem = (ElemType*)malloc((strSeq->length + 1) * sizeof(ElemType));
//     for (int i = 0; i < strSeq->length; i++)
//     {
//         *(a->elem + strSeq->length - i - 1) = *(strSeq->elem + i);
//     }
//     // 补上字符串结束符！
//     a->elem[strSeq->length] = '\0';
//     a->length = strSeq->length;
//     return a;
// }

StrSequence* reverseStr(StrSequence* strSeq)
{
    StrSequence* temp = (StrSequence*)malloc(sizeof(StrSequence));
    temp->elem = (ElemType*)malloc(strSeq->length*sizeof(ElemType));
    temp->length = strSeq->length;
    for(int i = 0;i<strSeq->length;i++){
        temp->elem[i] = strSeq->elem[strSeq->length-1-i];
    }
    // 最后再加上'\0'表示字符串结束符
    temp->elem[strSeq->length] = '\0';
    return temp;
}
```

##  13. <a name='DC01PE49'></a>DC01PE49 由一维数组构建一个序列
```C
#include "allinclude.h"  //DO NOT edit this line
// Status CreateSequence(Sequence &S, int n, ElemType *a) { 
//    // Add your code here
//    if(n<=0){
//       return ERROR;
//    }
//    S.elem = (ElemType*)malloc((n+1)*sizeof(ElemType));
//    for(int i=0; i<n; i++){
//       *(S.elem+i) = *(a+i);
//    }
//    S.length = n;
//    return OK;
// }

Status CreateSequence(Sequence &S, int n, ElemType *a) { 
   if(n <= 0)return ERROR;
   S.elem = (ElemType*)malloc(n*sizeof(ElemType));
   for(int i = 0;i<n;i++){
      S.elem[i] = a[i];
   }
   S.length = n;
   return true;
}
```

##  14. <a name='DC01PE61'></a>DC01PE61 构建一个值为x的结点
```C
#include "allinclude.h"  //DO NOT edit this line
LinkList MakeNode(ElemType x) { 
    // Add your code here
    LinkList a = (LinkList)malloc(sizeof(LNode));
    a->data = x;
    a->next = NULL;
    return a;
}
```

##  15. <a name='DC01PE63'></a>DC01PE63 构建长度为2且两个结点的值依次为x和y的链表
```C
#include "allinclude.h"  //DO NOT edit this line
// LinkList CreateLinkList(ElemType x, ElemType y) { 
//     // Add your code here
//     LinkList a = (LinkList)malloc(sizeof(LNode));
//     LinkList b = (LinkList)malloc(sizeof(LNode));
//     a->data = x;
//     b->data = y;
//     a->next = b;
//     b->next = NULL;
//    return a; // This is a temporary code. Change it if necessary.
// }

LinkList CreateLinkList(ElemType x, ElemType y) { 
    LinkList a = (LinkList)malloc(sizeof(LNode));
    LinkList b = (LinkList)malloc(sizeof(LNode));
    if(!a || !b){
        return NULL;
    }
    a->data = x;
    a->next = b;
    b->data = y;
    b->next = NULL;
    return a;
}
```

##  16. <a name='DC01PE65'></a>DC01PE65 构建长度为2的升序链表
```C
#include "allinclude.h"  //DO NOT edit this line
LinkList CreateOrdLList(ElemType x, ElemType y) { 
    // Add your code here
    ElemType small, large;
    if(x>y){
        small = y;
        large = x;
    }else {
        small = x;
        large = y;
    }
    
    LinkList a = (LinkList)malloc(sizeof(LNode));
    LinkList b = (LinkList)malloc(sizeof(LNode));

    a->data = small;
    b->data = large;
    a->next = b;
    b->next = NULL;

    return a;

}
```
