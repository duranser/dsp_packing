# DSP Packing for AMD Xilinx FPGAs

DSP slices are ofthen underutilized when performing low-precision arithmetic operations. 
DSP packing addresses this inefficiency by enabling multiple low-precision multiplications to be performed using a single DSP multiplier.
The fundamental principle of DSP packing involves combining multiple low-precision
operands into a wider operand through carefully selected bit shifts and concatenation.


Modern Xilinx FPGA architectures incorporate dedicated DSP slices to efficiently
implement arithmetic operations.
The DSP48E1 slice, employed in Xilinx 7-series FPGAs [1], contains:
* 25×18-bit signed multiplier,
* pre-adder,
* 48-bit arithmetic logic unit (ALU) supporting accumulation and pattern detection operations.


<p align="center">
  <img
    src="https://github.com/user-attachments/assets/c200dfc2-2b10-43de-9beb-3101dbc510a6"
    alt="DSP48E1"
    width="600"
  />
</p>

<p align="center"><em>Figure 1. DSP48E1 Architecture [1].</em></p>


The DSP48E2 architecture, employed in UltraScale and
UltraScale+ devices [2], introduces additional datapath capabilities:
* Extended multiplier width 27×18-bits,
* Additional accumulator feedback,
* Squaring support.


<p align="center">
  <img
    src="https://github.com/user-attachments/assets/0c783560-dd06-4ace-bab5-6e23f48c175e"
    alt="DSP48E2"
    width="610"
  />
</p>

<p align="center"><em>Figure 2. DSP48E2 Architecture [2].</em></p>



## INT8 x INT8 Packing

By INT8 x INT8 packing, two different multiplications sharing a common operand can be computed using a single DSP slice both DSP48E1 and DSP48E2 architectures.

Consider two unsigned 8-bit operands $a_0$ and $a_1$ packed with a 16-bit separation:

$$
A = a_0 + 2^{16}a_1
$$

Given a common unsigned 8-bit operand $b$, the multiplication of the packed operand by $b$ yields:

$$
P = Ab = a_0b + 2^{16}a_1b
$$

Therefore, using a 16-bit separation allows two independent multiplication results to be computed through a single hardware multiplication with a shared operand.
However, for signed multiplication there is a need for additional correction steps. 

When **Unsigned INT8 x Signed INT8** multiplication is packed into a single multiplication, a negative lower product introduces a borrow into the upper product's bit field.

The lower product is extracted as:

$$
p_0 = \mathrm{signed16}(P[15:0])
$$

The upper product is extracted and corrected as:

$$
p_1 = \mathrm{signed16}(P[31:16]) +
\begin{cases}
1, & p_0 < 0 \\
0, & p_0 \geq 0
\end{cases}
$$

For **Signed INT8 x Signed INT8** multiplication case, both operands must be sign-extended before the packing operation. 
The packed operand requires a signed 25-bit representation to accommodate the entire input range without overflow.

Multiplying the packed operand by the common signed operand $b$ yields:

$$
P = Ab = a_0b + 2^{16}a_1b
$$

The two multiplication results are defined as:

$$
p_0 = a_0b
$$

$$
p_1 = a_1b
$$

However, a negative lower product introduces a borrow into
the upper product's bit field. Therefore, a signed correction
step is required.

The lower product is directly extracted as:

$$
p_0 = \mathrm{signed16}(P[15:0])
$$

The upper product is extracted and corrected as:

$$
p_1 = \mathrm{signed16}(P[31:16]) +
\begin{cases}
1, & p_0 < 0 \\
0, & p_0 \geq 0
\end{cases}
$$

This technique increases arithmetic throughput and improves DSP
resource utilization in applications where multiple multiplication
operations share a common operand, such as digital signal processing,
image processing, matrix operations, and neural network acceleration.

## References

[1] AMD Xilinx, (2018). 7 Series DSP48E1 Slice User Guide, AMD Xilinx.

[2] AMD Xilinx, (2021). UltraScale Architecture DSP Slice User Guide, AMD Xilinx, v1.11 edition, https://docs.amd.com/v/u/en-US/ug579-ultrascale-dsp.
