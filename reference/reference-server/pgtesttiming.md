<a id="PGTESTTIMING"></a><a id="id-1.9.5.12.1"></a>

## pg_test_timing

pg_test_timing — 測量計時的額外負擔

## 語法

<a id="id-1.9.5.12.4.1"></a>

`pg_test_timing` [*`option`*...]

<a id="id-1.9.5.12.5"></a>

## 說明

pg_test_timing 是一個工具，用來測量你系統上計時的額外負擔，並確認系統時間從不倒退。它會在指定的時間長度內，盡可能快速地反覆讀取受支援的時鐘來源，然後印出連續兩次時鐘讀數之間所觀察到之差值的統計資訊，以及將會使用哪一個時鐘來源。

差值越小（但不為零）越好，因為這表示時鐘硬體越精確，而且取得一次時鐘讀數的額外負擔也越少。收集計時資料較慢的系統，可能會產生較不準確的 `EXPLAIN ANALYZE` 結果。

此工具也有助於判斷 `track_io_timing` 組態參數是否可能產生有用的結果，以及 TSC 時鐘來源（請參閱 [timing_clock_source](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-TIMING-CLOCK-SOURCE)）是否可用、是否會預設使用。

<a id="id-1.9.5.12.6"></a>

## 選項

pg_test_timing 接受下列命令列選項：

`-c cutoff`<br>`--cutoff=cutoff`
:   指定確切觀察到之計時持續時間（也就是系統時鐘值在相鄰兩次讀取之間的變化）清單的截止百分比。當累計百分比達到或超過此值時，清單就會結束，但觀察到的最大持續時間一定會印出。預設的截止值為 99.99。

`-d duration`<br>`--duration=duration`
:   指定測試持續時間，以秒為單位。持續時間越長，準確度會稍微好一些，也越有可能發現系統時鐘倒退的問題。預設的測試持續時間為 3 秒。

`-V`<br>`--version`
:   印出 pg_test_timing 版本後結束。

`-?`<br>`--help`
:   顯示 pg_test_timing 命令列引數的說明後結束。

<a id="id-1.9.5.12.7"></a>

## 用法

<a id="id-1.9.5.12.7.2"></a>

### 解讀結果

第一個輸出區塊有四個欄位，各資料列呈現計時持續時間（也就是連續時鐘讀數之間的差值）的位移一位 log2(ns) 直方圖。這不是傳統的 log2(n+1) 直方圖，因為它會另外計算零值，然後從值 1 開始改用 log2(ns)。

各欄位依序為：

- 大於或等於此區間內各持續時間的奈秒值
- 此區間內持續時間所佔的百分比
- 此區間與之前各區間內持續時間的累計百分比
- 此區間內持續時間的個數

第二個輸出區塊會提供更多細節，列出確切觀察到的計時差值。為了簡潔起見，當累計百分比超過使用者可選擇的截止值時，這份清單就會截斷。不過，觀察到的最大差值一定會顯示。

在支援 TSC 時鐘來源的平台上，還會另外顯示 `RDTSCP` 指令（用於一般計時需求，例如 `track_io_timing`）與 `RDTSC` 指令（用於 `EXPLAIN ANALYZE`）的輸出區段。輸出的最後會顯示 TSC 頻率（可能直接取自 CPU 資訊，也可能來自替代的校準機制），以及是否會預設使用 TSC 時鐘來源。

下方的範例結果顯示，系統時鐘計時中有 99.99% 的迴圈耗時介於 16 到 63 奈秒之間。在第二個區塊中，可以看到典型的迴圈時間是 40 奈秒，而且讀數看起來具有完整的奈秒精度。系統時鐘的結果之後，會以相同方式顯示 TSC 時鐘來源的結果。`RDTSCP` 指令顯示大多數迴圈在 20–30 奈秒內完成，而 `RDTSC` 指令最快，平均迴圈時間為 20 奈秒。在此範例中，預設會使用 TSC 時鐘來源，但可以將 `timing_clock_source` 設為 `system` 來停用它。

```

System clock source: clock_gettime (CLOCK_MONOTONIC)
Testing timing overhead for 3 seconds.
Average loop time including overhead: 44.67 ns
Histogram of timing durations:
   <= ns   % of total  running %      count
       0       0.0000     0.0000          0
       1       0.0000     0.0000          0
       3       0.0000     0.0000          0
       7       0.0000     0.0000          0
      15       0.0000     0.0000          0
      31      24.0606    24.0606    5385707
      63      75.8342    99.8948   16974658
     127       0.0900    99.9848      20143
     255       0.0069    99.9917       1542
     511       0.0014    99.9932        322
    1023       0.0003    99.9935         68
    2047       0.0001    99.9936         23
    4095       0.0036    99.9972        813
    8191       0.0018    99.9990        402
   16383       0.0005    99.9995        120
   32767       0.0001    99.9997         32
   65535       0.0001    99.9998         24

Observed timing durations up to 99.9900%:
      ns   % of total  running %      count
      29       3.6921     3.6921     826442
      30      16.6755    20.3676    3732628
      31       3.6930    24.0606     826637
      40      75.7761    99.8368   16961658
      41       0.0019    99.8387        431
...
     190       0.0003    99.9901         65
...
29657159       0.0000   100.0000          1

Clock source: RDTSCP
Average loop time including overhead: 37.32 ns
Histogram of timing durations:
   <= ns   % of total  running %      count
       0       0.0000     0.0000          0
       1       0.0000     0.0000          0
       3       0.0000     0.0000          0
       7       0.0000     0.0000          0
      15       0.0000     0.0000          0
      31      99.9499    99.9499   26782299
      63       0.0381    99.9880      10220
     127       0.0008    99.9889        224
     255       0.0052    99.9941       1403
     511       0.0013    99.9954        340
    1023       0.0001    99.9954         17
    2047       0.0000    99.9955          7
    4095       0.0021    99.9976        569
    8191       0.0013    99.9989        357
   16383       0.0005    99.9994        128
   32767       0.0003    99.9996         70
   65535       0.0001    99.9997         19

Observed timing durations up to 99.9900%:
      ns   % of total  running %      count
      20      16.9064    16.9064    4530201
      29      41.5214    58.4279   11125972
      30      41.5220    99.9499   11126126
      40       0.0089    99.9587       2374
...
     130       0.0007    99.9902        181
...
18501572       0.0000   100.0000          1

Fast clock source: RDTSC
Average loop time including overhead: 27.12 ns
Histogram of timing durations:
   <= ns   % of total  running %      count
       0       0.0000     0.0000          0
       1       0.0000     0.0000          0
       3       0.0000     0.0000          0
       7       0.0000     0.0000          0
      15       1.2247     1.2247     456231
      31      98.7566    99.9813   36789785
      63       0.0109    99.9921       4049
     127       0.0029    99.9951       1087
     255       0.0008    99.9959        305
     511       0.0007    99.9966        279
    1023       0.0000    99.9966          7
    2047       0.0001    99.9967         22
    4095       0.0018    99.9985        673
    8191       0.0010    99.9995        383
   16383       0.0003    99.9998         94
   32767       0.0001    99.9999         38
   65535       0.0000    99.9999          9

Observed timing durations up to 99.9900%:
      ns   % of total  running %      count
       9       0.6316     0.6316     235290
      10       0.5931     1.2247     220941
      20      91.4328    92.6574   34061442
      29       3.6427    96.3001    1357007
      30       3.6811    99.9813    1371336
      40       0.0089    99.9902       3325
...
61594291       0.0000   100.0000          1

TSC frequency source: x86, cpuid 0x15
TSC frequency in use: 2449228 kHz
TSC frequency from calibration: 2448603 kHz

TSC clock source will be used by default, unless timing_clock_source is set to 'system'.
```

<a id="id-1.9.5.12.8"></a>

## 另請參閱

[EXPLAIN](../sql-commands/sql-explain.md), [timing_clock_source](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-TIMING-CLOCK-SOURCE), [關於計時的 Wiki 討論](https://wiki.postgresql.org/wiki/Pg_test_timing)


---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/pgtesttiming.html)（原文版本：19.0；核對日期：2026-12-05）
