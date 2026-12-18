# compression benchmark
## running environment:
- hardware
    - Intel i3-N305
    - 32 GB DDR4 @ 3200MT/s
- software
    - ubuntu 26.04 (x86-64-v3)
    - Linux 7.0.0-48-generic
    - NETCDF4 lib installed by conda
        - netCDF 4.10.1
        - netCDF-Fortran 4.6.4
            - -march=nocona -mtune=haswell -ftree-vectorize -fPIC -fstack-protector-strong -fno-plt -O2 -ffunction-sections -pipe -fno-merge-constants
    - gcc version 16.2.0 (conda-forge gcc 16.2.0-8)
    - optimization flags: -Ofast -march=native

## test method
- use the default run configuration to forecast 5 days
    - lon = 96 ; lat = 48 ; lev = 8 
- time usage is taken from the `time` output
- output size measures the outputs of 3rd-5th day (73 outputs)
    - since earlier output are relatively regular and have better compression ratio
- reduced size percentage: $(\text{size}_\text{compression off} - \text{size}_\text{compressed})/(\text{size}_\text{compression off})\times 100$%
- s/t exchange ratio (space-time exchange ratio): $(\text{size}_\text{compression off} - \text{size}_\text{compressed})/ (\text{time}^\text{usr}_\text{compression} - \text{time}^\text{usr}_\text{compressed off})$

## results

| config                | time (real) (s) |  time (usr) (s) | time (sys) (s) | increased time (usr) (%) | output size (MB) | reduced size (%) | s/t exchange ratio |
| --------------------- | --------------- | --------------- | -------------- | ------------------------ | ---------------- | ---------------- | ------------------ |
| compression off       |           3.529 |           3.170 |          0.374 |                        0 |             58.3 |                0 |                n/a |
| deflate lv1           |           8.169 |           7.802 |          0.382 |                    146.1 |             48.5 |             16.8 |                2.1 |
| deflate lv2           |           8.542 |           8.188 |          0.370 |                    158.3 |             48.5 |             16.8 |                2.0 |
| deflate lv9           |          10.232 |           9.846 |          0.372 |                    210.6 |             48.4 |             17.0 |                1.5 |
| deflate lv1 + shuffle |           6.407 |           6.010 |          0.414 |                     89.6 |             41.2 |             29.3 |                6.0 |
| deflate lv2 + shuffle |           6.339 |           5.951 |          0.396 |                     87.7 |             41.1 |             29.5 |                6.2 |
| deflate lv9 + shuffle |          14.738 |          14.360 |          0.356 |                    353.0 |             40.5 |             30.5 |                1.6 |
| zstd lv1              |           4.301 |           3.844 |          0.465 |                     21.3 |             49.8 |             14.6 |               12.6 |
| zstd lv2              |           4.279 |           3.825 |          0.433 |                     20.7 |             49.8 |             14.6 |               13.0 |
| zstd lv4              |           4.413 |           3.992 |          0.437 |                     25.9 |             49.8 |             14.6 |               10.3 |
| zstd lv6              |           4.727 |           4.280 |          0.448 |                     35.0 |             49.8 |             14.6 |                7.7 |
| zstd lv10             |           4.846 |           4.390 |          0.473 |                     38.5 |             49.8 |             14.6 |                7.0 |
| zstd lv12             |           6.412 |           6.106 |          0.285 |                     92.6 |             49.8 |             14.6 |                2.9 |
| zstd lv14             |          14.367 |          14.127 |          0.254 |                    345.6 |             48.2 |             17.3 |                0.9 |
| zstd lv22             |          23.850 |          23.539 |          0.268 |                    642.6 |             48.0 |             17.7 |                0.5 |
| zstd lv1 + shuffle    |           4.400 |           3.934 |          0.446 |                     24.1 |             41.5 |             28.8 |               22.0 |
| zstd lv2 + shuffle    |           4.425 |           3.978 |          0.463 |                     25.5 |             41.2 |             29.3 |               21.2 |
| zstd lv4 + shuffle    |           4.608 |           4.180 |          0.407 |                     31.9 |             40.9 |             29.8 |               17.2 |
| zstd lv6 + shuffle    |           5.067 |           4.642 |          0.441 |                     46.4 |             40.9 |             29.8 |               11.8 |
| zstd lv10 + shuffle   |           5.712 |           5.279 |          0.412 |                     66.5 |             40.6 |             30.4 |                8.4 |
| zstd lv12 + shuffle   |           8.159 |           7.834 |          0.274 |                    147.1 |             40.6 |             30.4 |                3.8 |
| zstd lv22 + shuffle   |          28.687 |          28.399 |          0.250 |                    795.9 |             39.9 |             31.6 |                0.7 |
