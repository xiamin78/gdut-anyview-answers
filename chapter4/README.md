# 第4章

* 1. [DC04PE04 有序输出哈希表中的所有关键字](#DC04PE04)
* 2. [DC04PE15 链地址哈希表的构造](#DC04PE15)
* 3. [DC04PE30 计算链地址哈希表中的冲突次数](#DC04PE30)
* 4. [DC04PE35 在链地址哈希表中查找关键字，并记录查找过程中发生的冲突次数](#DC04PE35)

##  1. <a name='DC04PE04'></a>DC04PE04 有序输出哈希表中的所有关键字
```C
#include "allinclude.h"  //DO NOT edit this line
void PrintKeys(HashTable ht, void(*print)(StrKeyType))
{
    int letter;
    int i;
    char c;

    // 按首字母 A 到 Z 的顺序
    for (letter = 0; letter < 26; letter++) {
        // 每个字母都从头扫描哈希表
        for (i = 0; i < ht.size; i++) {
            if (ht.rcd[i].tag == 1) {
                c = ht.rcd[i].key[0];

                // 兼容大写和小写首字母
                if (c == 'A' + letter || c == 'a' + letter) {
                    print(ht.rcd[i].key);
                }
            }
        }
    }
}

// void PrintKeys(HashTable ht, void(*print)(StrKeyType))
// {
//     char first = 'A';
//     for(int i = 0;i<=('Z'-'A');i++){
//         for(int j = 0;j<ht.size;j++){
//             if(ht.rcd[j].tag == 0 || ht.rcd[j].tag == -1)continue;
//             if(ht.rcd[j].key[0] == first){
//                 print(ht.rcd[j].key);
//             }
//         }
//         first++;
//     }
// }
```

##  2. <a name='DC04PE15'></a>DC04PE15 链地址哈希表的构造
```C
#include "allinclude.h"  //DO NOT edit this line
// int BuildHashTab(ChainHashTab &H, int n, HKeyType es[])
// {
//     // 初始化哈希表
//     H.size = NUM;
//     H.count = 0;
//     H.rcd = new HLink[H.size];

//     for (int i = 0; i < H.size; i++) {
//         H.rcd[i] = NULL;
//     }

//     //插入关键字
//     for (int j = 0; j < n; j++) {
//         int key = Hash(H,es[j]);

//         if(H.rcd[j] == NULL){
//             H.rcd[j]->data = key;
//         }
//         if(H.rcd[j] != NULL){
//             HLink temp = H.rcd[j];
//             while(temp->next){
//                 Collision(H,temp);
//             }
//             temp->data = es[j];
//         }
//     }

//     // 依次插入每个关键字
//     // for (int i = 0; i < n; i++) {
//     //     int h = Hash(H, es[i]);

//     //     // 检查该桶中是否已经存在相同关键字
//     //     HLink p = H.rcd[h];
//     //     while (p != NULL) {
//     //         if (p->data == es[i]) {
//     //             return DUPLICATE;
//     //         }
//     //         p = p->next;
//     //     }

//     //     // 头插法插入新结点
//     //     HLink node = new HNode;
//     //     node->data = es[i];
//     //     node->next = H.rcd[h];
//     //     H.rcd[h] = node;

//     //     H.count++;
//     // }

//     return SUCCESS;
// }

int BuildHashTab(ChainHashTab &H, int n, HKeyType es[])
{
    if(n<=0)return 0;
    H.count = 0;
    H.size = NUM;
    H.rcd = (HLink*)malloc(H.size*sizeof(HLink));

    for(int k = 0;k<H.size;k++){
        H.rcd[k] = NULL;
    }

    for(int i = 0;i<n;i++){
        int temp = Hash(H,es[i]);
        if(H.rcd[temp] == NULL){
            HLink newNode = (HLink)malloc(sizeof(HNode));
            newNode->data = es[i];
            newNode->next = NULL;
            H.rcd[temp] = newNode;
        }else {
            // HLink p = H.rcd[temp];
            HLink newNode = (HLink)malloc(sizeof(HNode));
            newNode->data = es[i];
            newNode->next = H.rcd[temp];
            H.rcd[temp] = newNode;            
        }
        H.count++;
    }
    return H.count;
}
```

##  3. <a name='DC04PE30'></a>DC04PE30 计算链地址哈希表中的冲突次数
```C
#include "allinclude.h"
// int countConflics(LHashTable H)
// {
// 	int count = 0;
// 	for (int i = 0; i < H.size; i++) {
// 		if(H.rcd[i]){
// 			Node* temp = H.rcd[i];
// 			while(temp->next){
// 				count++;
// 				temp = temp->next;
// 			}
// 		}
// 	}
// 	return count;  //Temporary code. Modify it if necessary.
// }

int countConflics(LHashTable H)
{
	int count = 0;
	for(int i = 0;i<H.size;i++){
		Node* temp = H.rcd[i];
		if(temp == NULL)continue;
		temp = temp->next;
		while(temp!=NULL){
			temp = temp->next;
			count++;
		}
	}
	return count;
}
```

##  4. <a name='DC04PE35'></a>DC04PE35 在链地址哈希表中查找关键字，并记录查找过程中发生的冲突次数
```C
#include "allinclude.h"
// Node* searchLHash(LHashTable H, KeyType key, int &c)
// {
// 	c = 0;
// 	int position = H.hash(key,H.size);
// 	Node* result = H.rcd[position];
// 	while(result){
// 		c++;
// 		if(result->r.key == key){
// 			c--;
// 			return result;
// 		}
// 		result = result->next;
// 	}
// }

Node* searchLHash(LHashTable H, KeyType key, int &c)
{
	for(int i = 0;i<H.size;i++){
		c = 0;
		Node* temp = H.rcd[i];
		if(temp == NULL)continue;
		while(temp != NULL){
			if(temp->r.key == key)return temp;
			c++;
			temp = temp->next;
		}
	}
	return NULL;
}
```
