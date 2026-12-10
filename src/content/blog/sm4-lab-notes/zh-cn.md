---
title: SM4 分组密码学习笔记
pubDate: 2026-12-08
description: 从拆分 32 位字开始手算 SM4，附完整 S 盒、固定参数和标准样例的 32 轮加解密对照。
author: 眠云
slugId: sm4-lab-notes
image: ""
tags: ["密码学", "SM4", "分组密码"]
category: "密码学引论"
draft: true
---

在纸上算 SM4，可以先划出两块地方。一块从主密钥算出 32 个轮密钥，另一块拿这 32 个轮密钥去算数据。两边都是从四个字算出一个新字，再接着往右写。容易混的是查完 S 盒之后的循环左移位数，密钥和数据各用一套。

## 第一步　把输入拆成四个字

SM4 的明文分组、密文分组、主密钥各占 128 位，也就是 16 字节。以下数据都用十六进制写，轮号、移位位数和取模公式里的常数用十进制。

把十六进制串从左往右每 8 个字符截成一个 32 位字。字内按原来的字节顺序写，高位在左。明文的四个字记作 $X_0$ 到 $X_3$，主密钥的四个字记作 $MK_0$ 到 $MK_3$。第三讲和国标附录 A.1 的样例恰好使用同一串字节作为明文和主密钥，两份输入仍各算各的。

~~~text
原串     0123456789ABCDEFFEDCBA9876543210
拆成     01234567  89ABCDEF  FEDCBA98  76543210
首个字   01234567  =  01 23 45 67
~~~

每个字都写足 8 个十六进制字符，像首字开头的 0 也照写。算异或时可以每次对齐一个十六进制位，内部按位异或，无进位。例如 $A\oplus 5$ 就是二进制的 $1010\oplus0101=1111$，写回十六进制是 F。四个字保持等长，横向对齐就能直接算。

### 32 位循环左移

$\operatorname{ROL}_n(B)$ 表示把整个 32 位字 $B$ 循环左移 $n$ **位**。左端移出去的位按原顺序从右端补回。手算时每满 4 位可以先搬一个十六进制字符，余下的位再在整字的 32 个二进制位上移动。例如循环左移 13 位可以拆成先移 3 个十六进制字符，再移 1 位。

~~~text
ROL₈(89ABCDEF)  = ABCDEF89
ROL₁(80000001)  = 00000003
~~~

## 第二步　查 S 盒，再做线性变换

把输入字 $A$ 拆成四个字节，从左到右分别查同一张 S 盒。这一步记作 $\tau(A)$。以一个字节的第一个十六进制字符定行，第二个定列，查完的四个字节按原位置拼回一个字。比如 EF 查 E 行 F 列，得到 84。遇到 02，要去 **0 行 2 列**查 E9。

### SM4 S 盒

~~~text
行\列  0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
 0    D6 90 E9 FE CC E1 3D B7 16 B6 14 C2 28 FB 2C 05
 1    2B 67 9A 76 2A BE 04 C3 AA 44 13 26 49 86 06 99
 2    9C 42 50 F4 91 EF 98 7A 33 54 0B 43 ED CF AC 62
 3    E4 B3 1C A9 C9 08 E8 95 80 DF 94 FA 75 8F 3F A6
 4    47 07 A7 FC F3 73 17 BA 83 59 3C 19 E6 85 4F A8
 5    68 6B 81 B2 71 64 DA 8B F8 EB 0F 4B 70 56 9D 35
 6    1E 24 0E 5E 63 58 D1 A2 25 22 7C 3B 01 21 78 87
 7    D4 00 46 57 9F D3 27 52 4C 36 02 E7 A0 C4 C8 9E
 8    EA BF 8A D2 40 C7 38 B5 A3 F7 F2 CE F9 61 15 A1
 9    E0 AE 5D A4 9B 34 1A 55 AD 93 32 30 F5 8C B1 E3
 A    1D F6 E2 2E 82 66 CA 60 C0 29 23 AB 0D 53 4E 6F
 B    D5 DB 37 45 DE FD 8E 2F 03 FF 6A 72 6D 6C 5B 51
 C    8D 1B AF 92 BB DD BC 7F 11 D9 5C 41 1F 10 5A D8
 D    0A C1 31 88 A5 CD 7B BD 2D 74 D0 12 B8 E5 B4 B0
 E    89 69 97 4A 0C 96 77 7E 65 B9 F1 09 C5 6E C6 84
 F    18 F0 7D EC 3A DC 4D 20 79 EE 5F 3E D7 CB 39 48
~~~

查表拼好的字记作 $B=\tau(A)$。每一项循环左移都从 **同一个 $B$** 开始，最后把所有移位结果和原来的 $B$ 异或。数据走 $T(A)=L(\tau(A))$，轮密钥生成走 $T'(A)=L'(\tau(A))$。

$$
\begin{aligned}
\text{数据}\quad L(B) &=
B\oplus\operatorname{ROL}_2(B)\oplus\operatorname{ROL}_{10}(B)
 \oplus\operatorname{ROL}_{18}(B)\oplus\operatorname{ROL}_{24}(B)\\
\text{密钥}\quad L'(B) &=
B\oplus\operatorname{ROL}_{13}(B)\oplus\operatorname{ROL}_{23}(B)
\end{aligned}
$$

## 第三步　生成 32 个轮密钥

先把主密钥的四个字分别与系统参数 $FK_0$ 到 $FK_3$ 异或，得到 $K_0$ 到 $K_3$。之后每轮取一个固定参数 $CK_i$，和当前四字中的**后三字**异或。异或结果查 S 盒、做 $L'$，最后与当前的最左字异或。新得到的那个字直接抄进轮密钥表，再把四字窗口右移一格。

$$
\begin{aligned}
K_j &= MK_j\oplus FK_j && (j=0,1,2,3)\\
A &= K_{i+1}\oplus K_{i+2}\oplus K_{i+3}\oplus CK_i\\
rk_i &= K_{i+4}=K_i\oplus L'(\tau(A)) && (i=0,\ldots,31)
\end{aligned}
$$

~~~text
参数  FK₀       FK₁       FK₂       FK₃
数值  A3B1BAC6  56AA3350  677D9197  B27022DC
~~~

### CK 表

每行从左到右有 4 个字。例如第一行对应 $CK_0$ 到 $CK_3$，下一行对应 $CK_4$ 到 $CK_7$。需要现场生成时，$CK_i$ 从左到右的第 $j$ 个字节取 $((4i+j)\times7)\bmod256$，其中 $j=0,1,2,3$，各字节算好后写成两位十六进制再拼起来。例如 $i=0$ 得到 00、07、0E、15，$i=9$ 得到 FC、03、0A、11。

~~~text
i   CK[i]     CK[i+1]   CK[i+2]   CK[i+3]
00  00070E15  1C232A31  383F464D  545B6269
04  70777E85  8C939AA1  A8AFB6BD  C4CBD2D9
08  E0E7EEF5  FC030A11  181F262D  343B4249
12  50575E65  6C737A81  888F969D  A4ABB2B9
16  C0C7CED5  DCE3EAF1  F8FF060D  141B2229
20  30373E45  4C535A61  686F767D  848B9299
24  A0A7AEB5  BCC3CAD1  D8DFE6ED  F4FB0209
28  10171E25  2C333A41  484F565D  646B7279
~~~

### 从 K₀ 到 rk₀

~~~text
MK            01234567  89ABCDEF  FEDCBA98  76543210
FK            A3B1BAC6  56AA3350  677D9197  B27022DC
逐字异或      A292FFA1  DF01FEBF  99A12B0F  C42410CC

A = DF01FEBF ⊕ 99A12B0F ⊕ C42410CC ⊕ 00070E15
  = 8283CB69

S 盒输入      82 83 CB 69
S 盒输出      8A D2 41 22
B             8AD24122
ROL₁₃(B)      4824515A
ROL₂₃(B)      91456920
L′(B)         53B37958

K₄ = A292FFA1 ⊕ 53B37958 = F12186F9 = rk₀
~~~

下一轮的窗口是 $K_1,K_2,K_3,K_4$，用 $CK_1$ 算出 $K_5=rk_1$。最后一轮用 $K_{31},K_{32},K_{33},K_{34}$ 和 $CK_{31}$，得到 $K_{35}=rk_{31}$。

## 第四步　加密一个分组

从明文的 $X_0,X_1,X_2,X_3$ 起算。做法和密钥扩展相似，换成当轮的 $rk_i$ 和数据用的 $L$。第 $i$ 轮得到 $X_{i+4}$，下一轮取 $X_{i+1},X_{i+2},X_{i+3},X_{i+4}$。

$$
\begin{aligned}
A &= X_{i+1}\oplus X_{i+2}\oplus X_{i+3}\oplus rk_i\\
X_{i+4} &= X_i\oplus L(\tau(A))\qquad (i=0,\ldots,31)
\end{aligned}
$$

### 用 rk₀ 算出 X₄

~~~text
A = 89ABCDEF ⊕ FEDCBA98 ⊕ 76543210 ⊕ F12186F9
  = F002C39E

S 盒输入      F0 02 C3 9E
S 盒输出      18 E9 92 B1
B             18E992B1
ROL₂(B)       63A64AC4
ROL₁₀(B)      A64AC463
ROL₁₈(B)      4AC463A6
ROL₂₄(B)      B118E992
L(B)          26D99622

X₄ = 01234567 ⊕ 26D99622 = 27FAD345
~~~

第 31 轮做完，纸上最后四个字是 $X_{32},X_{33},X_{34},X_{35}$。输出时从最后一字往前抄，字内的字节顺序照旧。这一步是四字反序。

~~~text
最后四字  536E4246  86B3E94F  D206965E  681EDF34
反序输出  681EDF34  D206965E  86B3E94F  536E4246
密文      681EDF34D206965E86B3E94F536E4246
~~~

## 第五步　倒序取轮密钥解密

密文从左到右拆成四个字，记作 $D_0,D_1,D_2,D_3$。用原主密钥生成同一组轮密钥，解密从 $rk_{31}$ 开始取，最后用 $rk_0$。每轮照样先查正向 S 盒再做 $L$，解密结束也做一次四字反序。

### 用 rk₃₁ 算出 D₄

~~~text
D₀ 到 D₃     681EDF34  D206965E  86B3E94F  536E4246
A = D206965E ⊕ 86B3E94F ⊕ 536E4246 ⊕ 9124A012
  = 96FF9D45

S 盒输入      96 FF 9D 45
S 盒输出      1A 48 8C 73
B             1A488C73
ROL₂(B)       692231CC
ROL₁₀(B)      2231CC69
ROL₁₈(B)      31CC6922
ROL₂₄(B)      731A488C
L(B)          138D5078

D₄ = 681EDF34 ⊕ 138D5078 = 7B938F4C
~~~

$D_4$ 等于加密时的 $X_{31}$。加密第 31 轮中，$X_{35}$ 是 $X_{31}$ 与轮变换结果的异或。解密拿到 $X_{35}$ 和同样的三个参与字，后三字的异或与它们的排列顺序无关，因此能重新算出同一个轮变换结果。再异或一次，就消掉了它。课件第 39 页的四字循环换位做两次会把四个位置排成 3、4、1、2，做四次才恢复原来的排列。解密能复用轮运算，靠的是这里的异或关系。

继续算到 $D_{35}$，最后得到 $D_{32},D_{33},D_{34},D_{35}$。按 $D_{35},D_{34},D_{33},D_{32}$ 拼接，恢复出 0123456789ABCDEFFEDCBA9876543210。

### 加解密共用的轮运算

~~~text
(w0, w1, w2, w3) ← 从左往右拆分输入
for i = 0 到 31
    r ← 加密时取 rk[i]，解密时取 rk[31-i]
    A ← w1 ⊕ w2 ⊕ w3 ⊕ r
    t ← w0 ⊕ L(τ(A))
    (w0, w1, w2, w3) ← (w1, w2, w3, t)
输出 w3 || w2 || w1 || w0
~~~

## 标准样例逐轮对照

轮号从 0 开始。每行的 $rk_i$ 用于当轮加密，解密要去轮密钥列的第 $31-i$ 行取值。例如解密第 0 轮用第 31 行的 9124A012，得到的 $D_4$ 写在第 0 行。

~~~text
轮号  rk[i]     X[i+4]    D[i+4]
00    F12186F9  27FAD345  7B938F4C
01    41662B61  A18B4CB2  893450AD
02    5A6AB19A  11C1E22A  6FE46B75
03    7BA92077  CC13E2EE  EFF24FDC
04    367360F4  F87C5BD5  2FF60603
05    776A0C61  33220757  1DCDFA10
06    B6BB89B3  77F4C297  F4CBA1F9
07    24763151  7A96F2EB  6AE7725F
08    A520307C  27DAC07F  124B18AA
09    B7584DBD  42DD0F19  55A3BA22
10    C30753ED  B8A5DA02  ED1EC85E
11    7EE55B57  907127FA  AF2432C4
12    6988608C  8B952B83  F69E6888
13    30D895B7  D42B7C59  2FFC5831
14    44BA14AF  2FFC5831  D42B7C59
15    104495A1  F69E6888  8B952B83
~~~

~~~text
轮号  rk[i]     X[i+4]    D[i+4]
16    D120B428  AF2432C4  907127FA
17    73B55FA3  ED1EC85E  B8A5DA02
18    CC874966  55A3BA22  42DD0F19
19    92244439  124B18AA  27DAC07F
20    E89E641F  6AE7725F  7A96F2EB
21    98CA015A  F4CBA1F9  77F4C297
22    C7159060  1DCDFA10  33220757
23    99E1FD2E  2FF60603  F87C5BD5
24    B79BD80C  EFF24FDC  CC13E2EE
25    1D2115B0  6FE46B75  11C1E22A
26    0E228AEB  893450AD  A18B4CB2
27    F1780C81  7B938F4C  27FAD345
28    428D3654  536E4246  76543210
29    62293496  86B3E94F  FEDCBA98
30    01CF72E5  D206965E  89ABCDEF
31    9124A012  681EDF34  01234567
~~~

## 参考资料

- 《第 3 讲 SM4 与分组密码应用技术》第 19 至 36 页给出 S 盒、两套线性变换、轮运算和示例。
- 第 4 至 7 节给出通用规则。附录 A.1 可用来核对每轮密钥与加密状态。 [GB/T 32907-2016《信息安全技术 SM4 分组密码算法》](https://www.gmssl.cn/gmssl/down/GBT_32907-2016.pdf)

<span id="sm4-handout" hidden></span>

<style>
body:has(#sm4-handout) .markdown-content .katex-display {
  overflow-x: auto;
  overflow-y: hidden;
}

@media print {
  html:has(#sm4-handout) {
    --bg-color: white;
    --text-color: black;
  }

  html:has(#sm4-handout),
  body:has(#sm4-handout) {
    height: auto;
    overflow: visible;
  }

  body:has(#sm4-handout) > .min-h-screen {
    display: block;
    min-height: 0;
  }

  body:has(#sm4-handout) > .min-h-screen > :not(main),
  body:has(#sm4-handout) main > :not(:has(> .markdown-content)),
  body:has(#sm4-handout) main div:has(> .markdown-content) > :not(.markdown-content):not(:has(> h1)),
  body:has(#sm4-handout) main h1 ~ *,
  body:has(#sm4-handout) .markdown-content .copy-btn {
    display: none;
  }

  body:has(#sm4-handout) main div:has(> .markdown-content),
  body:has(#sm4-handout) main div:has(> h1),
  body:has(#sm4-handout) .markdown-content {
    max-width: none;
    margin: 0;
    padding: 0;
  }

  body:has(#sm4-handout) main h1 {
    margin: 0 0 1rem;
    padding: 0;
  }

  body:has(#sm4-handout) .markdown-content [data-aos] {
    opacity: 1 !important;
    transform: none !important;
    transition: none !important;
  }

  body:has(#sm4-handout) .markdown-content {
    font-size: 10.5pt;
    line-height: 1.5;
  }

  body:has(#sm4-handout) .markdown-content :is(h2, h3) {
    break-after: avoid;
    margin: 0.9em 0 0.4em;
    padding-bottom: 0.2em;
  }

  body:has(#sm4-handout) .markdown-content .code-block-wrapper,
  body:has(#sm4-handout) .markdown-content .katex-display {
    break-inside: avoid;
  }

  body:has(#sm4-handout) .markdown-content pre {
    overflow: visible;
    padding: 0.35rem 0.6rem;
    background: white !important;
    color: black !important;
  }

  body:has(#sm4-handout) .markdown-content pre code {
    font-size: 9pt;
  }
}
</style>
