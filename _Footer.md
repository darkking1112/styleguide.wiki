在 OFDM 系统中，一个数据包的端到端延迟（Latency）主要由以下几部分构成：

传输时延 $T_{tx}$
– 与码率（调制阶数 M、编码率 R、使用子载波数 $N_{sub}$）和包长 $L_{bits}$ 有关；
– 每个 OFDM 符号时长：
$T_sym$ = $T_u$ + $T_cp$ = 1/Δf + $T_cp$
其中 Δf 是子载波间隔，$T_u$=1/Δf，$T_cp$ 是循环前缀时长。
– 每符号可承载比特数： b_sym = N_sub · log2 M · R
– 所需符号数： N_sym = ceil( L_bits / b_sym )
– 传输时延：
T_tx = N_sym · T_sym

传播时延 T_prop
– 与传播距离 d 和信道中电磁波速 c 相关：
T_prop = d / c

处理时延 T_proc
– 发端 IFFT、译码、信号检测、FFT 等数字基带处理所需时间

队列时延 T_queue
– 等待发送、重传或调度所产生的排队延迟

于是，整个链路的总延迟可近似表示为：
T_total ≈ T_tx + T_prop + T_proc + T_queue

在高 SNR、实时系统中，T_cp、IFFT/FFT 处理和队列时延往往是可控的，关键瓶颈通常在于符号时长 T_sym（受 Δf、FFT 大小和 CP 长度限制）及传输时延 T_tx。