# Comparison of string interning and loading from memory rather than disk

|          Method | InternStrings | CopyToMemory |     Mean |     Error |    StdDev |    StdErr |   Median |      Min |      Max |
---------------- |-------------- |------------- |---------:|----------:|----------:|----------:|---------:|---------:|---------:|
 Achievement.dbc |         False |        False | 4.255 ms | 0.2883 ms | 0.8502 ms | 0.0850 ms | 3.848 ms | 3.352 ms | 6.822 ms |
 Achievement.dbc |         False |         True | 3.277 ms | 0.0400 ms | 0.0355 ms | 0.0095 ms | 3.284 ms | 3.220 ms | 3.326 ms |
 Achievement.dbc |          True |        False | 6.582 ms | 0.5579 ms | 1.6449 ms | 0.1645 ms | 6.835 ms | 3.973 ms | 9.745 ms |
 Achievement.dbc |          True |         True | 7.996 ms | 0.1260 ms | 0.1179 ms | 0.0304 ms | 7.956 ms | 7.843 ms | 8.247 ms |

#Load times

![Load time for Item-sparse.db2 (WDB2)](https://i.imgur.com/x13ULQH.png)
