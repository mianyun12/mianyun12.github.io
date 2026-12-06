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

![DES 全流程图。8 字节密钥经 PC-1、循环左移和 PC-2 生成 16 把子密钥。明文或密文经 IP 进入同一套轮函数，加密正序取子密钥，解密倒序取子密钥，最后经逆 IP 转回 8 字节。](./zh-cn.assets/des-flow.png)

图里的两条线在轮函数里接上。子密钥每把有 48 位，所以右半部要先从 32 位扩展到 48 位，异或完再用 S 盒压回 32 位。这样得到的结果才能和左半部异或。下面的代码片段和注释摘自 `1_des.c`。

## 把 8 个字节拆成 64 个字符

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

## 生成 16 把子密钥

密钥输入也是 8 字节。PC-1 留下 56 位有效密钥，并分成前后各 28 位的两组。我的代码把两组分别拷出来。每左移一位就先记下头部的字符，逐项左移后把它放到末尾，最后再写回同一个 `temp`。所以第二轮是在第一轮的移动结果上接着移。每轮移动结束后，PC-2 从这 56 位中选出当轮所需的 48 位。

下面只摘录表头和轮移位次数，方便对照代码调用。

~~~c
/*置换选择1*/
int PC_1[56] = { 56,48,40,32,24,16,8,

/*置换选择2*/
int PC_2[48] = { 13,16,10,23,0,4,2,27,

/*对左移次数的规定*/
int MOVE_TIMES[16] = { 1,1,2,2,2,2,2,2,1,2,2,2,2,2,2,1 };
~~~

~~~c
void DES_PC1_Transform(char key[],char result[])
{
    for (int i = 0; i < 56; i++)
    {
        result[i] = key[PC_1[i]];
    }
}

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

void DES_PC2_Transform(char ci_and_di[],char subkeys[])
{
    for (int i = 0; i < 48; i++)
    {
        subkeys[i] = ci_and_di[PC_2[i]];
    }
}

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

## 右半部的 32 位怎样走完一轮

IP、E、P 和逆 IP 都能写成按表取下标。IP、P 和逆 IP 按各自的表重排。E 扩展则会重复取一部分输入位置，把 32 位变成 48 位。这里列出表头和相应的实现。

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

~~~c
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

/*选择运算E*/
int DES_E_Transform(char data[48]) {
    int cnt;
    char temp[48];
    for (cnt = 0; cnt < 48; cnt++) {
        temp[cnt] = data[E_Table[cnt]];
    }
    memcpy(data, temp, 48);
    return 0;
}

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
~~~

E 扩展的结果和当轮子密钥异或后，`DES_SBOX` 每次从 `cur` 取 6 个字符。第 1 位和第 6 位拼成行号，中间 4 位拼成列号。例如 `011011` 的行号是二进制 `01`，列号是 `1101`，查第一张 S 盒时会取 `S[0][1][13]`。每次读 6 位只写回 4 位，写入位置 `4 * k` 始终在下一组的读取位置之前，可以在 `copyRight` 内完成这次压缩。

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

这一轮的最后几行可以盯住 `plainBits` 看。假设进入轮函数时的两半是 `L` 和 `R`，异或先把左半改成 `L ⊕ F(R, K)`，右半此时仍是 `R`。前 15 轮交换两半，所以下一轮拿到的是 `R` 和 `L ⊕ F(R, K)`。第 16 轮在异或后直接进入逆 IP，缓冲区的排列已经是 DES 规定的 `R16 || L16`。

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

## 倒序使用子密钥

异或两次就能消掉轮函数的输出。有了某轮的输出两半，原右半已经保存在其中一半，拿它和同一把子密钥就能重算 `F`。这就是为什么解密入口重排 `subKeys` 后，可以继续调用 `DES_EncryptBlock`。

菜单读入 16 个十六进制字符，每两个字符解析成一个字节。代码里的 `mingwen`、`password` 和 `miwen` 放的是文本，`plainBlock`、`key` 和 `cipherBlock` 放的才是参与运算的字节。下面是菜单入口中处理这些缓冲区和倒序子密钥的原代码。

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
