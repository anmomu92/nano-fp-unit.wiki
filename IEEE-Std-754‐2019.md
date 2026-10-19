> [!WARNING]
>
> This page is a short and superficial summary of the Standard. For more details, refer to the original.

The IEEE Std 754 is an standard developed by the IEEE Computer Society. There have been several revisions of the standard approved over the years since its conception. The latest revision approved, which this unit is based upon, is the 2019.

# Formats

There are two major kind of formats: binary and decimal.

## Binary

Binary formats are encoded in *k* bits divided in the following fields:

- Sign bit (S): 1 bit
- Exponent field (E): $w$ bits.

$E = e + bias$
- Significand field (T): $t = p - 1$ bits.

$T = d_1d_2...d_{p-1}$, where $d_0$ is the implicit bit.

Below it is shown a table where the value of the different parameters for the various formats are indicated:

| Parameter | binary16 | binary32 | binary64 | binary128 | binary{k} (k ≥ 128) |
|---|---|---|---|---|---|
| k, storage width in bits | 16 | 32 | 64 | 128 | multiple of 32 |
| p, precision in bits | 11 | 24 | 53 | 113 | $k - round(4 × log_2(k)) + 13$ |
| emax, maximum exponent e | 15 | 127 | 1023 | 16383 | $2^{(k – p – 1)} – 1$ |
| **Encoding parameters** | | | | | |
| bias, E − e | 15 | 127 | 1023 | 16383 | emax |
| sign bit | 1 | 1 | 1 | 1 | 1 |
| w, exponent field width in bits | 5 | 8 | 11 | 15 | $round(4 × log_2(k)) – 13$ |
| t, trailing significand field width in bits | 10 | 23 | 52 | 112 | $k – w – 1$ |
| k, storage width in bits | 16 | 32 | 64 | 128 | $1 + w + t$ |

Depending fo the *E* and *T* fields, data can be classified as follows:

- $E = 2^w - 1$ and $T \ne 0$ $\Rightarrow$ NaN
- $E = 2^w - 1$ and $T = 1$ $\Rightarrow$ $\pm \infty$
- $E = (1, 2^w - 1)$ and $T = [0, 2^p-1]$ $\Rightarrow$ Normal finite number
- $E = 0$ and $T \ne 0$ $\Rightarrow$ Subnormal number
- $E = 0$ and $T = 0$ $\Rightarrow$ $\pm 0$

## Decimal

So far, the design does not support decimal formats, so they are not explain here. For more information, refer to Clause 3.5 of IEEE 754-2019 Std.