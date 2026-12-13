# 第8章

* 1. [DC08PE12 创建有向图的邻接数组存储结构](#DC08PE12)
* 2. [DC08PE15 在图G中，相对于k顶点的当前邻接顶点m，求下一个邻接顶点。](#DC08PE15)
* 3. [DC08PE17 在图G中设置顶点v到顶点w的弧或边](#DC08PE17)
* 4. [DC08PE21 计算以邻接表方式存储的有向图G中某顶点的出度。](#DC08PE21)
* 5. [DC08PE22 计算以邻接表方式存储的有向图G中某顶点的入度](#DC08PE22)
* 6. [DC08PE32 创建有向图的邻接表存储结构](#DC08PE32)
* 7. [DC08PE34 创建无向图的邻接表存储结构](#DC08PE34)

##  1. <a name='DC08PE12'></a>DC08PE12 创建有向图的邻接数组存储结构
```C
#include "allinclude.h"  //DO NOT edit this line
// Status CreateDG(MGraph &G, VexType *vexs, int n,
//                            ArcInfo *arcs, int e) 
// {    // Add your code here
//     //设置顶点数和边数
//     G.n = n;
//     G.e = e;
//     // 设置图的类型
//     G.kind = DG;
//     // 设置顶点数组
//     for(int i = 0; i < n;i++){
//         G.vexs[i] = vexs[i];
//     }
//     // 初始化关系数组
//     for(int i = 0;i < n;i++){
//         for(int j = 0;j < n;j++){
//             G.arcs[i][j].adj = 0;// 表示无权图
//             G.arcs[i][j].info = NULL;              
//         }
//     }
//     // 输入边的信息
//     for(int k = 0;k < e;k++){
//         int v_idx = -1;
//         int w_idx = -1;
//         for(int i = 0;i<n;i++){
//             if(G.vexs[i] == arcs[k].v) v_idx = i;
//             if(G.vexs[i] == arcs[k].w) w_idx = i;
//         }
//         if(v_idx != -1 && w_idx != -1){
//             G.arcs[v_idx][w_idx].adj = 1;
//         }
//     }
//     return OK;
// }

Status CreateDG(MGraph &G, VexType *vexs, int n,
                           ArcInfo *arcs, int e) 
{    // Add your code here
    if(n<0 || e<0)return false;
    G.n = n;
    G.e = e;
    G.kind = DG;

    for(int i = 0; i<G.n ;i++){
        G.vexs[i] = vexs[i];
    }

    for(int x = 0;x<G.n;x++){
        for(int y = 0;y<G.n;y++){
            G.arcs[x][y].adj = 0;
            G.arcs[x][y].info = NULL;
        }
    }
    for(int j = 0; j<G.e ;j++){
        int v = -1;
        int w = -1;
        for(int k = 0; k<G.n ;k++){
            if(arcs[j].v == G.vexs[k])v = k;
            if(arcs[j].w == G.vexs[k])w = k;
        }
        if(v != -1 && w != -1){
            G.arcs[v][w].adj = 1;
        }
    }
    return true;
}
```

##  2. <a name='DC08PE15'></a>DC08PE15 在图G中，相对于k顶点的当前邻接顶点m，求下一个邻接顶点。
```C
#include "allinclude.h"  //DO NOT edit this line
int NextAdjVex(MGraph G, int k, int m) 
{   // Add your code here
    if(k<0 || k>G.n || m<0 || m>G.n){
        return -1;
    }
    for(int i = m+1;i<G.n;i++){
        if(G.arcs[k][i].adj != 0 && G.arcs[k][i].adj != INFINITY){
            return i;
        }
    }
    return -1;
}
```

##  3. <a name='DC08PE17'></a>DC08PE17 在图G中设置顶点v到顶点w的弧或边
```C
#include "allinclude.h"  //DO NOT edit this line
Status SetArc(MGraph &G, VexType v, VexType w, ArcCell info) 
{  // Add your code here
    // 转化为下标
    int vcopy = -1;
    int wcopy = -1;
    for(int i = 0;i<G.n;i++){
        if(G.vexs[i] == v)vcopy = i;
        if(G.vexs[i] == w)wcopy = i;
    }
    // 查找并设置边
    if(vcopy != -1 && wcopy != -1){
        if(G.arcs[vcopy][wcopy].adj != 1){
            G.e++;
            G.arcs[vcopy][wcopy] = info;
            return true;
        }
        return false;
    }
}
```

##  4. <a name='DC08PE21'></a>DC08PE21 计算以邻接表方式存储的有向图G中某顶点的出度。
```C
#include "allinclude.h"  //DO NOT edit this line
int outDegree(ALGraph G, int k) 
{  // Add your code here
    if(k<0 || k>G.n){
        return -1;
    }
    int result = 0;
    AdjVexNode *temp = G.vexs[k].firstArc;
    while(temp){
        result++;
        temp = temp->next;
    }
    return result;
}
```

##  5. <a name='DC08PE22'></a>DC08PE22 计算以邻接表方式存储的有向图G中某顶点的入度
```C
#include "allinclude.h"  //DO NOT edit this line
int inDegree(ALGraph G, int k) 
{   // Add your code here
    if(k<0 || k>G.n){
        return -1;
    }
    int result = 0;
    for(int i = 0;i<G.n;i++){
        AdjVexNode* temp = G.vexs[i].firstArc;
        while(temp){
            if(temp->adjvex == k){
                result++;
            }
            temp = temp->next;
        }
    }
    return result;
}
```

##  6. <a name='DC08PE32'></a>DC08PE32 创建有向图的邻接表存储结构
```C
#include "allinclude.h"  //DO NOT edit this line
Status CreateDG(ALGraph &G, VexType *vexs, int n,
                            ArcInfo *arcs, int e) 
{  // Add your code here
    
    // 设置结点数量和边数量
    G.n = n;
    G.e = e;
    // 设置图的类型
    G.kind = DG;
    // 设置结点数组
    for(int i = 0;i<G.n;i++){
        G.vexs[i].data = vexs[i];
        G.vexs[i].firstArc = NULL;
    }
    // 设置标志数组
    // 先分配内存
    G.tags = (int*)malloc(n*sizeof(int));
    for(int i = 0;i<G.n;i++){
        G.tags[i] = 0;
    }
    // 设置边的数组
    for(int j = 0;j<G.e;j++){
        int v = -1;
        int w = -1;
        for(int k;k<G.n;k++){
            if(G.vexs[k].data == arcs[j].v)v = k;
            if(G.vexs[k].data == arcs[j].w)w = k;
        }
        if(v == -1 || w == -1){
            return false;
        }
        // 分配内存
        AdjVexNode *p = (AdjVexNode*)malloc(sizeof(AdjVexNode));
        p->adjvex = w;
        p->next = G.vexs[v].firstArc;
        G.vexs[v].firstArc = p;
    }

    return true;

}
```

##  7. <a name='DC08PE34'></a>DC08PE34 创建无向图的邻接表存储结构
```C
#include "allinclude.h"  //DO NOT edit this line
Status CreateUDG(ALGraph &G, VexType *vexs, int n,
                             ArcInfo *arcs, int e) 
{  // Add your code here

    // 设置结点数量和边数量
    G.n = n;
    G.e = e;
    // 设置图的类型
    G.kind = UDG;
    // 设置结点数组
    for(int i = 0;i<G.n;i++){
        G.vexs[i].data = vexs[i];
        G.vexs[i].firstArc = NULL;
    }
    // 设置标志数组
    // 先分配内存
    G.tags = (int*)malloc(n*sizeof(int));
    for(int i = 0;i<G.n;i++){
        G.tags[i] = 0;
    }
    // 设置边的数组
    for(int j = 0;j<G.e;j++){
        int v = -1;
        int w = -1;
        for(int k;k<G.n;k++){
            if(G.vexs[k].data == arcs[j].v)v = k;
            if(G.vexs[k].data == arcs[j].w)w = k;
        }
        if(v == -1 || w == -1){
            return false;
        }
        // 分配内存(正)
        AdjVexNode *temp1 = (AdjVexNode*)malloc(sizeof(AdjVexNode));
        temp1->adjvex = w;
        temp1->next = G.vexs[v].firstArc;
        G.vexs[v].firstArc = temp1;
        // 分配内存(反)
        AdjVexNode *temp2 = (AdjVexNode*)malloc(sizeof(AdjVexNode));
        temp2->adjvex = v;
        temp2->next = G.vexs[w].firstArc;
        G.vexs[w].firstArc = temp2;
        
    }

    return true;
}
```
