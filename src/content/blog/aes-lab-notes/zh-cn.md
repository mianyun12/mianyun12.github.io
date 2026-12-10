---
title: AES-128 分组密码实验笔记
pubDate: 2026-11-04
description: 用 C 实现 AES-128，从轮密钥里的字节下标讲到状态数组、有限域查表和加解密次序。
author: 眠云
slugId: aes-lab-notes
image: ""
tags: ["密码学", "AES", "分组密码"]
category: "密码学引论"
draft: false
---

写 AES 的轮密钥扩展时，我特意在注释里记了教材里的 `i`。教材按 4 字节的“字”编号，我手里的 `k[11][16]` 最后一维却按字节编号。想弄清为什么第一式用的是上一轮的下标 `13`，可以先把 `k[i-1][12]` 到 `k[i-1][15]` 当成一个整体，再跟着代码看它怎么转一格。

## AES-128 算法总体流程

![AES-128整体运行流程图](./zh-cn.assets/AES-128整体运行流程图.png)

程序读入各 32 个十六进制字符的密钥和数据，每两个字符转成一个字节。16 字节的种子密钥经过 `KeyExpansion`，加密和解密都直接使用得到的 11 组轮密钥。下文代码和注释摘自 `2_aes.c`。

## 第一步：准备数据和数组

假设输入的 16 个字节分别是：

```c
unsigned char a[16] = {
    0x00, 0x01, 0x02, 0x03,
    0x04, 0x05, 0x06, 0x07,
    0x08, 0x09, 0x0a, 0x0b,
    0x0c, 0x0d, 0x0e, 0x0f
};
```

AES 按照**先填满一列，再填下一列**的方式构造矩阵。

![image-20261208201420511](./zh-cn.assets/image-20261208201420511.png)

对应的数组下标为：
$$
State=\begin{pmatrix}
a[0]&a[4]&a[8]&a[12]\\
a[1]&a[5]&a[9]&a[13]\\
a[2]&a[6]&a[10]&a[14]\\
a[3]&a[7]&a[11]&a[15]
\end{pmatrix}
$$

## 第二步：实现四种基本变换

S盒、逆S盒在第70页。

### 字节替换

```c
//字节代替
void SubBytes(unsigned char* a)
{
    //从a[0]开始，取一个字节,用它的前半字节当行、后半字节当列,在S盒找到对应的格子,把查到的值写回原位a[0]
    for (int i = 0; i < 16; i++)
    {
        a[i] = S[a[i]];//S是一维表,下标就是字节的数值本身.拆半字节只在查纸上的16×16表格时才需要做
    } 
}
```

### 行移位

初始的矩阵就是经过字节替换后得到的矩阵。具体操作如下表：

| 行数（从 0 开始） | 操作              |
| ----------------- | ----------------- |
| 第 0 行           | 不移动            |
| 第 1 行           | 循环左移 1 个字节 |
| 第 2 行           | 循环左移 2 个字节 |
| 第 3 行           | 循环左移 3 个字节 |

```c
//行移位
void ShiftRows(unsigned char* a)
{
    unsigned char b[16];
    //把16个字节按列优先填进4×4方格：第1列从上到下填a[0] a[1] a[2] a[3]
    //第0行不动,第1行整体左移1格(最左边那个绕到最后),第2行移2格,第3行移3格
    //最终得到以下结果
    b[0]  = a[0];   b[4]  = a[4];   b[8]  = a[8];   b[12] = a[12];
    b[1]  = a[5];   b[5]  = a[9];   b[9]  = a[13];  b[13] = a[1];
    b[2]  = a[10];  b[6]  = a[14];  b[10] = a[2];   b[14] = a[6];
    b[3]  = a[15];  b[7]  = a[3];   b[11] = a[7];   b[15] = a[11];
    for (int i = 0; i < 16; i++)
        a[i] = b[i];
}
```

### 列混合

正常做法：

假设原矩阵的一列为：
$$

\begin{pmatrix}
a_0\\a_1\\a_2\\a_3
\end{pmatrix}
$$
将固定矩阵乘上这一列：
$$

\begin{pmatrix}
b_0\\b_1\\b_2\\b_3
\end{pmatrix}
=
\begin{pmatrix}
02&03&01&01\\
01&02&03&01\\
01&01&02&03\\
03&01&01&02
\end{pmatrix}
\begin{pmatrix}
a_0\\a_1\\a_2\\a_3
\end{pmatrix}
$$
展开以后就是四条公式：
$$

\begin{aligned}
b_0&=02a_0\oplus03a_1\oplus a_2\oplus a_3\\
b_1&=a_0\oplus02a_1\oplus03a_2\oplus a_3\\
b_2&=a_0\oplus a_1\oplus02a_2\oplus03a_3\\
b_3&=03a_0\oplus a_1\oplus a_2\oplus02a_3
\end{aligned}
$$
这里的乘法不是普通的整数乘法，而是有限域上的乘法，加法则使用异或。

但是因为太复杂了，所以这里用查表法简化了：

~~~c
//乘法表 x2,第x项存的就是x乘2的答案
byte S2[256] =
{
    0x00,0x02,0x04,0x06,0x08,0x0a,0x0c,0x0e,0x10,0x12,0x14,0x16,0x18,0x1a,0x1c,0x1e,
    0x20,0x22,0x24,0x26,0x28,0x2a,0x2c,0x2e,0x30,0x32,0x34,0x36,0x38,0x3a,0x3c,0x3e,
    0x40,0x42,0x44,0x46,0x48,0x4a,0x4c,0x4e,0x50,0x52,0x54,0x56,0x58,0x5a,0x5c,0x5e,
    0x60,0x62,0x64,0x66,0x68,0x6a,0x6c,0x6e,0x70,0x72,0x74,0x76,0x78,0x7a,0x7c,0x7e,
    0x80,0x82,0x84,0x86,0x88,0x8a,0x8c,0x8e,0x90,0x92,0x94,0x96,0x98,0x9a,0x9c,0x9e,
    0xa0,0xa2,0xa4,0xa6,0xa8,0xaa,0xac,0xae,0xb0,0xb2,0xb4,0xb6,0xb8,0xba,0xbc,0xbe,
    0xc0,0xc2,0xc4,0xc6,0xc8,0xca,0xcc,0xce,0xd0,0xd2,0xd4,0xd6,0xd8,0xda,0xdc,0xde,
    0xe0,0xe2,0xe4,0xe6,0xe8,0xea,0xec,0xee,0xf0,0xf2,0xf4,0xf6,0xf8,0xfa,0xfc,0xfe,
    0x1b,0x19,0x1f,0x1d,0x13,0x11,0x17,0x15,0x0b,0x09,0x0f,0x0d,0x03,0x01,0x07,0x05,
    0x3b,0x39,0x3f,0x3d,0x33,0x31,0x37,0x35,0x2b,0x29,0x2f,0x2d,0x23,0x21,0x27,0x25,
    0x5b,0x59,0x5f,0x5d,0x53,0x51,0x57,0x55,0x4b,0x49,0x4f,0x4d,0x43,0x41,0x47,0x45,
    0x7b,0x79,0x7f,0x7d,0x73,0x71,0x77,0x75,0x6b,0x69,0x6f,0x6d,0x63,0x61,0x67,0x65,
    0x9b,0x99,0x9f,0x9d,0x93,0x91,0x97,0x95,0x8b,0x89,0x8f,0x8d,0x83,0x81,0x87,0x85,
    0xbb,0xb9,0xbf,0xbd,0xb3,0xb1,0xb7,0xb5,0xab,0xa9,0xaf,0xad,0xa3,0xa1,0xa7,0xa5,
    0xdb,0xd9,0xdf,0xdd,0xd3,0xd1,0xd7,0xd5,0xcb,0xc9,0xcf,0xcd,0xc3,0xc1,0xc7,0xc5,
    0xfb,0xf9,0xff,0xfd,0xf3,0xf1,0xf7,0xf5,0xeb,0xe9,0xef,0xed,0xe3,0xe1,0xe7,0xe5
};

//乘法表 x3,第x项存的就是x乘3的答案
byte S3[256] =
{
    0x00,0x03,0x06,0x05,0x0c,0x0f,0x0a,0x09,0x18,0x1b,0x1e,0x1d,0x14,0x17,0x12,0x11,
    0x30,0x33,0x36,0x35,0x3c,0x3f,0x3a,0x39,0x28,0x2b,0x2e,0x2d,0x24,0x27,0x22,0x21,
    0x60,0x63,0x66,0x65,0x6c,0x6f,0x6a,0x69,0x78,0x7b,0x7e,0x7d,0x74,0x77,0x72,0x71,
    0x50,0x53,0x56,0x55,0x5c,0x5f,0x5a,0x59,0x48,0x4b,0x4e,0x4d,0x44,0x47,0x42,0x41,
    0xc0,0xc3,0xc6,0xc5,0xcc,0xcf,0xca,0xc9,0xd8,0xdb,0xde,0xdd,0xd4,0xd7,0xd2,0xd1,
    0xf0,0xf3,0xf6,0xf5,0xfc,0xff,0xfa,0xf9,0xe8,0xeb,0xee,0xed,0xe4,0xe7,0xe2,0xe1,
    0xa0,0xa3,0xa6,0xa5,0xac,0xaf,0xaa,0xa9,0xb8,0xbb,0xbe,0xbd,0xb4,0xb7,0xb2,0xb1,
    0x90,0x93,0x96,0x95,0x9c,0x9f,0x9a,0x99,0x88,0x8b,0x8e,0x8d,0x84,0x87,0x82,0x81,
    0x9b,0x98,0x9d,0x9e,0x97,0x94,0x91,0x92,0x83,0x80,0x85,0x86,0x8f,0x8c,0x89,0x8a,
    0xab,0xa8,0xad,0xae,0xa7,0xa4,0xa1,0xa2,0xb3,0xb0,0xb5,0xb6,0xbf,0xbc,0xb9,0xba,
    0xfb,0xf8,0xfd,0xfe,0xf7,0xf4,0xf1,0xf2,0xe3,0xe0,0xe5,0xe6,0xef,0xec,0xe9,0xea,
    0xcb,0xc8,0xcd,0xce,0xc7,0xc4,0xc1,0xc2,0xd3,0xd0,0xd5,0xd6,0xdf,0xdc,0xd9,0xda,
    0x5b,0x58,0x5d,0x5e,0x57,0x54,0x51,0x52,0x43,0x40,0x45,0x46,0x4f,0x4c,0x49,0x4a,
    0x6b,0x68,0x6d,0x6e,0x67,0x64,0x61,0x62,0x73,0x70,0x75,0x76,0x7f,0x7c,0x79,0x7a,
    0x3b,0x38,0x3d,0x3e,0x37,0x34,0x31,0x32,0x23,0x20,0x25,0x26,0x2f,0x2c,0x29,0x2a,
    0x0b,0x08,0x0d,0x0e,0x07,0x04,0x01,0x02,0x13,0x10,0x15,0x16,0x1f,0x1c,0x19,0x1a
};
~~~

~~~c
//列混合
void MixColumns(unsigned char* a)
{
    unsigned char b[16];
    //真正的做法是取出一列,逐个算每个字节的2倍和3倍:2倍用xtime函数,3倍就是2倍再异或自己
    //然后按下面4个式子算出新的4个字节,写回原来那 4个位置4列各做一次,总共4遍
    /*
    b0 = 2x0 ⊕ 3x1 ⊕  x2 ⊕  x3
    b1 =  x0 ⊕ 2x1 ⊕ 3x2 ⊕  x3
    b2 =  x0 ⊕  x1 ⊕ 2x2 ⊕ 3x3
    b3 = 3x0 ⊕  x1 ⊕  x2 ⊕ 2x3
    */
    //这里要注意的是乘2不是整数乘法,而是左移一位；如果移出去的最高位是1，就再异或 0x1B
    //但是我们没学,所以改成了直接查表
    b[0]  = S2[a[0]]  ^ S3[a[1]]  ^ a[2]      ^ a[3];
    //b[i]的获取规则:4个为一组,4个字节排成一列，从第i个开始，紧挨着的两个字节分别乘2、乘3,如果数完四个就从头开始,形成一个环状数
    b[1]  = S2[a[1]]  ^ S3[a[2]]  ^ a[3]      ^ a[0];
    b[2]  = S2[a[2]]  ^ S3[a[3]]  ^ a[0]      ^ a[1];
    b[3]  = S2[a[3]]  ^ S3[a[0]]  ^ a[1]      ^ a[2];
    b[4]  = S2[a[4]]  ^ S3[a[5]]  ^ a[6]      ^ a[7];
    b[5]  = S2[a[5]]  ^ S3[a[6]]  ^ a[7]      ^ a[4];
    b[6]  = S2[a[6]]  ^ S3[a[7]]  ^ a[4]      ^ a[5];
    b[7]  = S2[a[7]]  ^ S3[a[4]]  ^ a[5]      ^ a[6];
    b[8]  = S2[a[8]]  ^ S3[a[9]]  ^ a[10]     ^ a[11];
    b[9]  = S2[a[9]]  ^ S3[a[10]] ^ a[11]     ^ a[8];
    b[10] = S2[a[10]] ^ S3[a[11]] ^ a[8]      ^ a[9];
    b[11] = S2[a[11]] ^ S3[a[8]]  ^ a[9]      ^ a[10];
    b[12] = S2[a[12]] ^ S3[a[13]] ^ a[14]     ^ a[15];
    b[13] = S2[a[13]] ^ S3[a[14]] ^ a[15]     ^ a[12];
    b[14] = S2[a[14]] ^ S3[a[15]] ^ a[12]     ^ a[13];
    b[15] = S2[a[15]] ^ S3[a[12]] ^ a[13]     ^ a[14];

    for (int i = 0; i < 16; i++)
        a[i] = b[i];
}
~~~

### 轮密钥加

将当前的 State 矩阵与当前轮密钥对应位置的元素进行异或。
$$

State=State\oplus K_i
$$

```c
//轮密钥加
void AddRoundKey(unsigned char* a, unsigned char* roundkey)
{
    for (int i = 0; i < 16; i++)//只做16次按位异或
        a[i] ^= roundkey[i];
}

```

## 第三步：轮密钥的生成

用户只输入了一个 16 字节的密钥，而在AES 中连续四个字节组成一个字（Word）。

![image-20261208204853564](./zh-cn.assets/image-20261208204853564.png)

原始密钥是：
$$
 K_0=(W_0,W_1,W_2,W_3) 
$$
现在需要生成：
$$
 K_1=(W_4,W_5,W_6,W_7) 
$$
生成规则为：
$$
 \boxed{ \begin{aligned} W_4&=W_0\oplus g(W_3)\\ W_5&=W_1\oplus W_4\\ W_6&=W_2\oplus W_5\\ W_7&=W_3\oplus W_6 \end{aligned}} 
$$
其中只有第一个字的生成比较特殊，需要经过`g`函数。那么`g`函数究竟做了什么？

一共三步：

| 步骤      | 操作                         |
| --------- | ---------------------------- |
| ① RotWord | 四个字节整体循环左移一个字节 |
| ② SubWord | 四个字节分别查 S 盒          |
| ③ Rcon    | 第一个字节与当前轮常数异或   |

![image-20261208205512929](./zh-cn.assets/image-20261208205512929.png)

其中轮常数：

```c
//轮常数
int RC[10] = { 0x01, 0x02, 0x04, 0x08, 0x10, 0x20, 0x40, 0x80, 0x1b, 0x36 };
```

代码实现如下：

```c
/* ================== 二、轮密钥扩展 ================== */
/* K：16 字节种子密钥；k：11 组、每组 16 字节的轮密钥（k[0]~k[10]） */
void KeyExpansion(unsigned char K[16], unsigned char k[11][16])
{
    for (int i = 0; i < 16; i++)//在分组密码中,定义了每个字是4个字节,而这里规定了nk=4,代表密钥本身由4个字组成
        k[0][i] = K[i];//因此取16字节种子密钥

    for (int i = 1; i < 11; i++)
    {
        //一共40个新字,每4个新字中的第1个需要做运算,教材中的i指的是第i个字,这里的i指的是第i个字节
        //首先四个字节整体向左移一位。然后查S表,对于每个字节,前半字节定行,后半字节定列,再与表RC中的常数异或
        //因为RC表的常数只有1字节,后面的全部补0,只会影响第一个字节的秘钥,所以只写与第一个字节的秘钥异或
        //最后还要和它们的往前数第四个字异或
        k[i][0]  = k[i - 1][0]  ^ S[k[i - 1][13]] ^ RC[i - 1];
        k[i][1]  = k[i - 1][1]  ^ S[k[i - 1][14]];
        k[i][2]  = k[i - 1][2]  ^ S[k[i - 1][15]];
        k[i][3]  = k[i - 1][3]  ^ S[k[i - 1][12]];
        //以下的字对应的i模4不等于0,等于他们的往前数前四个字与前一个字异或
        k[i][4]  = k[i - 1][4]  ^ k[i][0];
        k[i][5]  = k[i - 1][5]  ^ k[i][1];
        k[i][6]  = k[i - 1][6]  ^ k[i][2];
        k[i][7]  = k[i - 1][7]  ^ k[i][3];
        k[i][8]  = k[i - 1][8]  ^ k[i][4];
        k[i][9]  = k[i - 1][9]  ^ k[i][5];
        k[i][10] = k[i - 1][10] ^ k[i][6];
        k[i][11] = k[i - 1][11] ^ k[i][7];
        k[i][12] = k[i - 1][12] ^ k[i][8];
        k[i][13] = k[i - 1][13] ^ k[i][9];
        k[i][14] = k[i - 1][14] ^ k[i][10];
        k[i][15] = k[i - 1][15] ^ k[i][11];
    }
}
```

## 第四步：编写完整的加密函数和解密函数

`AddRoundKey` 将状态与 16 字节轮密钥逐字节异或。它在第 1 轮之前先用一次 `k[0]`，第 1 到第 9 轮各放在字节代替、行移位和列混合之后。第 10 轮做完字节代替和行移位，就直接加 `k[10]`。

~~~c
//加密主函数
void AES(unsigned char plaintext[16], unsigned char ciphertext[16],//128bit说明有16字节，要准备16个元素
         unsigned char k[11][16], int Round)//k是轮密钥表
{
    for (int i = 0; i < 16; i++)
        ciphertext[i] = plaintext[i];//ciphertext只是一个输入的缓冲区,没有任何实际含义

    AddRoundKey(ciphertext, k[0]);

    for (int round = 1; round < Round; round++)
    {
        SubBytes(ciphertext);
        ShiftRows(ciphertext);
        MixColumns(ciphertext);
        AddRoundKey(ciphertext, k[round]);
    }

    SubBytes(ciphertext);
    ShiftRows(ciphertext);
    AddRoundKey(ciphertext, k[Round]);
}

~~~

解密从加密结束的地方往回走。先加 `k[10]` 消掉最后一次异或，再调用 `InvShiftRows` 和 `InvSubBytes`。到第 9 轮的末端时，依次撤销这轮的轮密钥加、列混合、行移位和字节代替。重复到第 1 轮，再对剩下的状态加 `k[0]`，就得到原分组。逆列混合与正向一样按列取四个字节，换用 `0E`、`0B`、`0D`、`09` 的乘法表。

~~~c
// 逆S盒
byte IS[256] =
~~~

~~~c
/* ================== 四、解密部分 ================== */

//逆字节代替
void InvSubBytes(unsigned char* a)
{
    for (int i = 0; i < 16; i++)
        a[i] = IS[a[i]];//查逆S表
}

//逆行移位
void InvShiftRows(unsigned char* a)
{
    unsigned char b[16];
    //第0行不动,第1行右移1,第2行右移2,第3行右移3
    b[0]  = a[0];   b[4]  = a[4];   b[8]  = a[8];   b[12] = a[12];
    b[1]  = a[13];  b[5]  = a[1];   b[9]  = a[5];   b[13] = a[9];
    b[2]  = a[10];  b[6]  = a[14];  b[10] = a[2];   b[14] = a[6];
    b[3]  = a[7];   b[7]  = a[11];  b[11] = a[15];  b[15] = a[3];

    for (int i = 0; i < 16; i++)
        a[i] = b[i];
}

//逆列混合
void InvMixColumns(unsigned char* a)
{
    unsigned char b[16];
    //乘的系数换成0e 0b 0d 09,所以是SE SB SD S9
    b[0]  = SE[a[0]]  ^ SB[a[1]]  ^ SD[a[2]]  ^ S9[a[3]];
    b[1]  = SE[a[1]]  ^ SB[a[2]]  ^ SD[a[3]]  ^ S9[a[0]];
    b[2]  = SE[a[2]]  ^ SB[a[3]]  ^ SD[a[0]]  ^ S9[a[1]];
    b[3]  = SE[a[3]]  ^ SB[a[0]]  ^ SD[a[1]]  ^ S9[a[2]];
    b[4]  = SE[a[4]]  ^ SB[a[5]]  ^ SD[a[6]]  ^ S9[a[7]];
    b[5]  = SE[a[5]]  ^ SB[a[6]]  ^ SD[a[7]]  ^ S9[a[4]];
    b[6]  = SE[a[6]]  ^ SB[a[7]]  ^ SD[a[4]]  ^ S9[a[5]];
    b[7]  = SE[a[7]]  ^ SB[a[4]]  ^ SD[a[5]]  ^ S9[a[6]];
    b[8]  = SE[a[8]]  ^ SB[a[9]]  ^ SD[a[10]] ^ S9[a[11]];
    b[9]  = SE[a[9]]  ^ SB[a[10]] ^ SD[a[11]] ^ S9[a[8]];
    b[10] = SE[a[10]] ^ SB[a[11]] ^ SD[a[8]]  ^ S9[a[9]];
    b[11] = SE[a[11]] ^ SB[a[8]]  ^ SD[a[9]]  ^ S9[a[10]];
    b[12] = SE[a[12]] ^ SB[a[13]] ^ SD[a[14]] ^ S9[a[15]];
    b[13] = SE[a[13]] ^ SB[a[14]] ^ SD[a[15]] ^ S9[a[12]];
    b[14] = SE[a[14]] ^ SB[a[15]] ^ SD[a[12]] ^ S9[a[13]];
    b[15] = SE[a[15]] ^ SB[a[12]] ^ SD[a[13]] ^ S9[a[14]];

    for (int i = 0; i < 16; i++)
        a[i] = b[i];
}

//解密主函数
void InvAES(unsigned char ciphertext[16], unsigned char plaintext[16],
            unsigned char k[11][16], int Round)
{
    for (int i = 0; i < 16; i++)
        plaintext[i] = ciphertext[i];

    AddRoundKey(plaintext, k[Round]);
    InvShiftRows(plaintext);
    InvSubBytes(plaintext);

    for (int round = Round - 1; round > 0; round--)
    {
        AddRoundKey(plaintext, k[round]);
        InvMixColumns(plaintext);
        InvShiftRows(plaintext);
        InvSubBytes(plaintext);
    }

    AddRoundKey(plaintext, k[0]);
}
~~~

## 用课件密文和 FIPS 197 样例复验

补写笔记时用 MinGW GCC 6.3.0 编译了原程序，通过菜单选加密或解密，输入密钥和对应数据。课件样例的明文以 ASCII 的 `bingo!` 开头，末尾有十个零字节。回加密时把这些字节一并输入，得到原密文。另用 AES-128 的已知答案核对了两个方向。下面的数据都用十六进制表示。 [NIST FIPS 197（2001 年版附录 C.1）](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.197.pdf#page=40)

### 课件样例

用以下密钥解密课件密文，输出表中所列明文。用同一密钥加密这组明文，输出仍为下方的密文。

- 密钥 `31323334353637383132333435363738`
- 明文 `62696E676F2100000000000000000000`
- 密文 `6268D2379C89E1A357F0D4EA9822C9D1`


### 已知答案

用以下密钥加密所列明文，实际输出与FIPS 197 的已知答案的密文一致。再用它解密所列密文，输出与原明文一致。

- 密钥 `000102030405060708090A0B0C0D0E0F`
- 明文 `00112233445566778899AABBCCDDEEFF`
- 密文 `69C4E0D86A7B0430D8CDB78070B4C55A`
