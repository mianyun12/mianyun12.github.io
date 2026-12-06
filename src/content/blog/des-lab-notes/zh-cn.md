---
title: DES 分组密码实验笔记
pubDate: 2026-10-28
description: 从字符数组写起，用 C 实现 DES 的子密钥生成和 16 轮 Feistel 运算，再用课件密文验证加解密。
author: 眠云
slugId: des-lab-notes
image: ""
tags: ["密码学", "DES", "分组密码"]
category: "密码学引论"
draft: false
---

这次用 C 写 DES，一个 8 字节的分组进来，我先把它拆成 64 个 `'0'` 和 `'1'`。这样看课件里的置换表时，表上每个数都能直接对应到数组下标。后面做异或、查 S 盒，再把 64 个字符装回 8 个字节，都得沿用这个约定。

## DES 算法总体流程

![des_flowchart](./zh-cn.assets/des_flowchart.jpg)

图里的两条线在轮函数里接上。子密钥每把有 48 位，所以右半部要先从 32 位扩展到 48 位，异或完再用 S 盒压回 32 位。这样得到的结果才能和左半部异或。下面的代码片段和注释摘自 `1_des.c`。

## 第一步：将数据转换为二进制数组（把 8 个字节拆成 64 个字符）

`Char8ToBit64` 逐字节取位，从最高位开始。取出来的数只有 0 和 1，加上 `'0'` 后才存进数组。比如字节 `0x62` 会拆成 `01100010`，每一位都占一个 `char`。这也解释了 `DES_XOR` 里为什么直接比较两个字符。两个字符相同就写 `'0'`，不同就写 `'1'`。

~~~c
void Char8ToBit64(char char_8_block[],char bit_64_block[])
{
    int index = 0;
    for (int i = 0; i < 8; i++)
    {
        unsigned int n = char_8_block[i];
        for (int j = 0; j < 8; j++)
        {
            bit_64_block[index++] = ((n >> (7 - j)) & 1u) + '0';
        }
    }
}

void DES_XOR(char copyRight[],char sunkeys[],int len)//异或结果放在copyRight里面
{
    char res[48] = {0};
    for (int i = 0; i < len; i++)
    {
        if (copyRight[i] != sunkeys[i])
        {
            res[i] = '1';
        }
        else
        {
            res[i] = '0';
        }
    }
    memcpy(copyRight,res,len);
}

~~~

回到字节时，`Bit64ToChar8` 每读到一位就把累积值乘 2，再加上这一位的数值。写满一个字节后，把读取位置往前推 8 个字符。

~~~c
void Bit64ToChar8(char bit_64_block[],char char_8_block[])
{
    int cur = 0;//标记当前正在处理的64比特字节的位置
    int index = 0;
    for (int i = 0; i < 8; i++)
    {
        char temp_num[8] = {0};
        memcpy(temp_num,bit_64_block + cur,8);
        int fin_num = 0;
        for (int j = 0; j < 8; j++)
        {
            fin_num = fin_num * 2 + (temp_num[j] - '0');
        }
        char_8_block[index++] = fin_num;
        cur += 8;
    }
}
~~~

## 第二步：生成16个子密钥

```c
/*置换选择1*/
int PC_1[56] = { 56,48,40,32,24,16,8,
0,57,49,41,33,25,17,
9,1,58,50,42,34,26,
18,10,2,59,51,43,35,
62,54,46,38,30,22,14,
6,61,53,45,37,29,21,
13,5,60,52,44,36,28,
20,12,4,27,19,11,3 };

/*置换选择2*/
int PC_2[48] = { 13,16,10,23,0,4,2,27,
14,5,20,9,22,18,11,3,
25,7,15,6,26,19,12,1,
40,51,30,36,46,54,29,39,
50,44,32,47,43,48,38,55,
33,52,45,41,49,35,28,31 };

/*对左移次数的规定*/
int MOVE_TIMES[16] = { 1,1,2,2,2,2,2,2,1,2,2,2,2,2,2,1 };
```

### 首先进行PC-1置换：**从原始64位密钥中挑选56位，并重新排列。**

```c
void DES_PC1_Transform(char key[],char result[])
{
    for (int i = 0; i < 56; i++)
    {
        result[i] = key[PC_1[i]];
    }
}
```

| 置换后的数据 | 从原密钥哪里取 |
| ------------ | -------------- |
| `temp[0]`    | `key[56]`      |
| `temp[1]`    | `key[48]`      |
| `temp[2]`    | `key[40]`      |
| `temp[3]`    | `key[32]`      |

然后将`temp`的前28位放到数组C中，后28位放到数组D中。

### 循环左移

```c
void DES_ROL(char ci_and_di[],int movetimes)
{
    char ci[28] = {0};
    char di[28] = {0};
    char* cur = ci_and_di;
    memcpy(ci,cur,28 * sizeof(char));
    cur += 28;
    memcpy(di,cur,28 * sizeof(char));
    for (int i = 0; i < movetimes; i++)
    {
        char temp = ci[0];
        for (int j = 0; j < 27; j++)
        {
            ci[j] = ci[j + 1];
        }
        ci[27] = temp;
    }
    for (int i = 0; i < movetimes; i++)
    {
        char temp = di[0];
        for (int j = 0; j < 27; j++)
        {
            di[j] = di[j + 1];
        }
        di[27] = temp;
    }
    memcpy(ci_and_di,ci,28 * sizeof(char));
    memcpy(ci_and_di + 28,di,28 * sizeof(char));
}
```

然后根据`MOVE_TIMES`规定的左移位数对C、D数组分别进行循环左移。

![image-20261206212929499](./zh-cn.assets/image-20261206212929499.png)

**每一轮都是在上一轮的基础上继续左移，而不是重新从 C₀、D₀ 开始左移。**

### 将 C 和 D 合并，进行 PC-2 置换

上一节的 `DES_ROL` 用末尾两次 `memcpy` 将循环左移后的 C、D 各写回 28 位。生成子密钥时，这 56 位数据就存放在 `temp` 里。接着调用 `DES_PC2_Transform`，按 `PC_2` 表选出 48 位，写入当轮的子密钥数组。

```c
void DES_PC2_Transform(char ci_and_di[],char subkeys[])
{
    for (int i = 0; i < 48; i++)
    {
        subkeys[i] = ci_and_di[PC_2[i]];
    }
}
```

### 最终整合成生成子密钥的函数

~~~c
/*生成子密钥*/
int DES_MakeSubKeys(char key[64], char subKeys[16][48]) {
    char temp[56];
    int cnt;
    DES_PC1_Transform(key, temp);                                 /*PC1置换,temp前28是C0,后28是D0*/
    for (cnt = 0; cnt < 16; cnt++) {                              /*16轮迭代，产生16个子密钥*/
        DES_ROL(temp, MOVE_TIMES[cnt]);                           /*循环左移*/
        DES_PC2_Transform(temp, subKeys[cnt]);                    /*PC2置换，产生子密钥*/
    }
    return 0;
}
~~~

## 第三步：对明文进行加密

~~~c
/*初始置换表IP*/
int IP_Table[64] = { 57,49,41,33,25,17,9,1,

/*逆初始置换表IP^-1*/
int IP_1_Table[64] = { 39,7,47,15,55,23,63,31,

/*扩充置换表E*/
int E_Table[48] = { 31, 0, 1, 2, 3, 4,

/*置换函数P*/
int P_Table[32] = { 15,6,19,20,28,11,27,16,
~~~

### 对明文进行初始置换 IP

这个操作和 PC-1 完全一样，只不过使用的是不同的置换表。

```c
/*IP置换*/
int DES_IP_Transform(char data[64]) {
    int cnt;
    char temp[64];
    for (cnt = 0; cnt < 64; cnt++) {
        temp[cnt] = data[IP_Table[cnt]];
    }
    memcpy(data, temp, 64);
    return 0;
}
```

然后把左边的32位放到L0，右边32位放到R0。

### 轮函数f

它的输入有两个：

- 32位的右半部分明文数据 R；
- 48位的当前轮子密钥 K。

最终输出32位数据。

![image-20261206215437044](./zh-cn.assets/image-20261206215437044.png)

#### E 扩展置换

因为右半部分 R 只有32位，而子密钥有48位，两者无法直接进行逐位异或。所以首先需要将 R 扩展为48位。

```c
/*选择运算E*/
int DES_E_Transform(char data[48]) //事实上data一开始只存了右半部分R（只有32位有数据）
{
    int cnt;
    char temp[48];
    for (cnt = 0; cnt < 48; cnt++) {
        temp[cnt] = data[E_Table[cnt]];
    }
    memcpy(data, temp, 48);
    return 0;
}
```

#### S盒替换

拓展后的R与子密钥逐位异或后，利用以下S盒数组：

```c
int S[8][4][16];
```

三个下标分别代表：

| 下标   | 取值范围 | 含义          |
| ------ | -------- | ------------- |
| 第一个 | 0～7     | 使用第几个S盒 |
| 第二个 | 0～3     | 查表的行号    |
| 第三个 | 0～15    | 查表的列号    |

然后把48位数据分成八组，每组6bit：

![image-20261206220323676](./zh-cn.assets/image-20261206220323676.png)

![image-20261206220418660](./zh-cn.assets/image-20261206220418660.png)

下面摘录八张 S 盒各自的开头。

~~~c
/*S盒*/
int S[8][4][16] =
/*S1*/
{ { { 14,4,13,1,2,15,11,8,3,10,6,12,5,9,0,7 },

/*S2*/
{ { 15,1,8,14,6,11,3,4,9,7,2,13,12,0,5,10 },

/*S3*/
{ { 10,0,9,14,6,3,15,5,1,13,12,7,11,4,2,8 },

/*S4*/
{ { 7,13,14,3,0,6,9,10,1,2,8,5,11,12,4,15 },

/*S5*/
{ { 2,12,4,1,7,10,11,6,8,5,3,15,13,0,14,9 },

/*S6*/
{ { 12,1,10,15,9,2,6,8,0,13,3,4,14,7,5,11 },

/*S7*/
{ { 4,11,2,14,15,0,8,13,3,12,9,7,5,10,6,1 },

/*S8*/
{ { 13,2,8,4,6,15,11,1,10,9,3,14,5,0,12,7 },
~~~

实现代码如下：

~~~c
void DES_SBOX(char copyRight[])
{
    char* cur = copyRight;
    for (int k = 0; k < 8; k++)//6个一组,查8次
    {
        char temp_num[6] = {0};
        memcpy(temp_num,cur,6);
        char hang_char[2] = {0};
        char lie_char[4] = {0};
        hang_char[0] = temp_num[0];
        hang_char[1] = temp_num[5];
        int index = 0;
        for (int j = 1; j <= 4; j++)
        {
            lie_char[index++] = temp_num[j];
        }
        int hang = 0;
        int lie = 0;
        for (int i = 0; i < 2; i++)
        {
            hang = hang * 2 + (hang_char[i] - '0');
        }
        for (int i = 0; i < 4; i++)
        {
            lie = lie * 2 + (lie_char[i] - '0');
        }
        int box_num = S[k][hang][lie];
        char si[4] = {0};
        int index_si = 0;
        for (int jj = 0; jj < 4; jj++)
        {
            si[index_si++] = ((box_num >> (3 - jj)) & 1u) + '0';
        }
        memcpy(copyRight + 4 * k,si,4);
        cur += 6;
    }
}

void DES_Swap(char left[],char right[])//left是64个元素,right是32个元素，最终输出left
{
    char temp[32];
    memcpy(temp, left, 32);
    memcpy(left, right, 32);
    memcpy(right, temp, 32);
}
~~~

#### p置换

经过 S 盒处理之后，数据已经从48位变成了32位。然后把这32位数据按照P数组进行排列即可。

```c
/*P置换*/
int DES_P_Transform(char data[32]) {
    int cnt;
    char temp[32];
    for (cnt = 0; cnt < 32; cnt++) {
        temp[cnt] = data[P_Table[cnt]];
    }
    memcpy(data, temp, 32);
    return 0;
}
```



#### 完成16轮加密迭代

![image-20261206221029348](./zh-cn.assets/image-20261206221029348.png)



#### 交换拼接并进行逆初始置换

![image-20261206221153243](./zh-cn.assets/image-20261206221153243.png)

图里按标准轮递推先得到 `L16 || R16`，再交换成 `R16 || L16`。代码的前 15 轮在异或后调用 `DES_Swap`，第 16 轮则由 `cnt != 15` 跳过交换。此时异或结果 `R16` 留在左半，旧右半 `R15` 就是 `L16`，仍在右半。因此 `plainBits` 已按 `R16 || L16` 排列，可以直接做逆 IP。

```c
/*IP逆置换*/
int DES_IP_1_Transform(char data[64]) {
    int cnt;
    char temp[64];
    for (cnt = 0; cnt < 64; cnt++) {
        temp[cnt] = data[IP_1_Table[cnt]];
    }
    memcpy(data, temp, 64);
    return 0;
}
```

### 最终整合成加密明文的函数

~~~c
/*加密单个分组*/
int DES_EncryptBlock(char plainBlock[8], char subKeys[16][48], char cipherBlock[8]) {
    char plainBits[64];//明文64比特
    char copyRight[48];//右边32位,即Ri
    int cnt;

    Char8ToBit64(plainBlock, plainBits);//plainBlock是明文块
    /*初始置换（IP置换）*/
    DES_IP_Transform(plainBits);

    /*16轮迭代*/
    for (cnt = 0; cnt < 16; cnt++) {
        memcpy(copyRight, plainBits + 32, 32);

        /*将右半部分进行扩展置换，从32位扩展到48位*/
        DES_E_Transform(copyRight);

        /*将右半部分与子密钥进行异或操作*/
        DES_XOR(copyRight, subKeys[cnt], 48);

        /*异或结果进入S盒，输出32位结果*/
        DES_SBOX(copyRight);

        /*P置换*/
        DES_P_Transform(copyRight);

        /*将明文左半部分与右半部分进行异或*/
        DES_XOR(plainBits, copyRight, 32);

        if (cnt != 15) {
            /*最终完成左右部的交换*/
            DES_Swap(plainBits, plainBits + 32);
        }
    }

    /*逆初始置换（IP^-1置换）*/
    DES_IP_1_Transform(plainBits);
    Bit64ToChar8(plainBits, cipherBlock);
    return 0;
}
~~~



## 第四步：对密文进行解密

解密是整个 DES 实现过程中最简单的部分。

因为 DES 采用 Feistel 结构，所以**加密和解密可以使用完全相同的程序，唯一需要改变的是子密钥的使用顺序。**

| 迭代次数 | 加密使用的子密钥 | 解密使用的子密钥 |
| -------- | ---------------- | ---------------- |
| 第1轮    | K₁               | K₁₆              |
| 第2轮    | K₂               | K₁₅              |
| 第3轮    | K₃               | K₁₄              |
| ……       | ……               | ……               |
| 第15轮   | K₁₅              | K₂               |
| 第16轮   | K₁₆              | K₁               |

加密时：

```c
F(R, subkey[i], result);
```

解密时：

```c
F(R, subkey[15 - i], result);
```

其他操作全部保持不变。

注意，**不需要倒着执行轮函数内部的操作，也不需要编写 S 盒的逆函数。**

~~~c
int main()
{
    SetConsoleOutputCP(CP_UTF8);
    SetConsoleCP(CP_UTF8);

    int choose;
    char mingwen[17] = {0};     // 十六进制明文字符串
    char password[17] = {0};    // 十六进制密钥字符串
    char miwen[17] = {0};       // 十六进制密文字符串

    char plainBlock[8] = {0};   // 八字节明文
    char cipherBlock[8] = {0};  // 八字节密文
    char key[8] = {0};          // 八字节密钥
    char keyBits[64];           // 密钥的64个比特字符
    char subKeys[16][48];       // 16轮子密钥

    const char *hexChars = "0123456789abcdefABCDEF";

    printf("1. 加密\n");
    printf("2. 解密\n");
    printf("请选择：\n");

    if (scanf("%d", &choose) != 1)
        return 1;

    if (choose != 1 && choose != 2)
    {
        printf("选择错误。\n");
        return 1;
    }

    /* 加密和解密都需要密钥 */
    printf("请输入密钥（16位十六进制数，不加0x）：\n");

    if (scanf("%16s", password) != 1)
        return 1;

    if (strlen(password) != 16 ||
        strspn(password, hexChars) != 16)
    {
        printf("密钥格式错误。\n");
        return 1;
    }

    /* 密钥字符串转换为8字节密钥 */
    for (int i = 0; i < 8; i++)
    {
        unsigned int keyByte;
        sscanf(password + 2 * i, "%2x", &keyByte);
        key[i] = (char)keyByte;
    }

    /* 生成子密钥 */
    Char8ToBit64(key, keyBits);
    DES_MakeSubKeys(keyBits, subKeys);

    switch (choose)
    {
    case 1:
    {
        printf("输入明文进行加密（16位十六进制数，不加0x）：\n");

        if (scanf("%16s", mingwen) != 1)
            return 1;

        if (strlen(mingwen) != 16 ||
            strspn(mingwen, hexChars) != 16)
        {
            printf("明文格式错误。\n");
            return 1;
        }

        /* 明文字符串转换为8字节明文 */
        for (int i = 0; i < 8; i++)
        {
            unsigned int plainByte;
            sscanf(mingwen + 2 * i, "%2x", &plainByte);
            plainBlock[i] = (char)plainByte;
        }

        DES_EncryptBlock(plainBlock, subKeys, cipherBlock);

        /* 8字节密文转换为十六进制字符串 */
        for (int i = 0; i < 8; i++)
        {
            sprintf(miwen + 2 * i, "%02X",
                    (unsigned char)cipherBlock[i]);
        }

        printf("密文：0x%s\n", miwen);
        break;
    }

    case 2:
    {
        printf("输入密文进行解密（16位十六进制数，不加0x）：\n");

        if (scanf("%16s", miwen) != 1)
            return 1;
        if (strlen(miwen) != 16 ||
            strspn(miwen, hexChars) != 16)
        {
            printf("密文格式错误。\n");
            return 1;
        }

        /* 密文字符串转换为8字节密文 */
        for (int i = 0; i < 8; i++)
        {
            unsigned int cipherByte;
            sscanf(miwen + 2 * i, "%2x", &cipherByte);
            cipherBlock[i] = (char)cipherByte;
        }

        /* 解密时将子密钥顺序倒过来 */
        for (int i = 0; i < 8; i++)
        {
            char temp[48];

            memcpy(temp, subKeys[i], 48);
            memcpy(subKeys[i], subKeys[15 - i], 48);
            memcpy(subKeys[15 - i], temp, 48);
        }

        /* 轮结构相同，倒序使用子密钥即可解密 */
        DES_EncryptBlock(cipherBlock, subKeys, plainBlock);

        /* 8字节明文转换为十六进制字符串 */
        for (int i = 0; i < 8; i++)
        {
            sprintf(mingwen + 2 * i, "%02X",
                    (unsigned char)plainBlock[i]);
        }

        printf("解密后的明文：0x%s\n", mingwen);
        break;
    }
    }

    return 0;
}
~~~

## 用课件密文和已知答案复验

补写笔记时用 MinGW GCC 6.3.0 编译了原程序。先输入课件给出的密钥和密文，再把解出的明文用同一密钥加密回去。我也用《实验一 DES 分步讲解》里的已知答案各跑了一次加密和解密。下面的数据都用十六进制表示。

### 课件样例

用以下密钥解密课件密文，输出表中所列明文。用同一密钥加密这组明文，实际输出与课件密文相同。

- 密钥 `3132333435363738`
- 明文 `62696E676F000000`
- 密文 `05CD4E9311ED3AAE`


### 已知答案

用以下密钥加密所列明文，实际输出与《实验一 DES 分步讲解》里的已知答案的密文一致。再用它解密所列密文，输出与原明文一致。

- 密钥 `133457799BBCDFF1`
- 明文 `0123456789ABCDEF`
- 密文 `85E813540F0AB405`

课件明文的前 5 个字节读成 ASCII 是 `bingo`，后面有三个零字节。核对回加密时用的是完整的 8 字节。置换和轮函数的标准定义见 [NIST FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final)。
