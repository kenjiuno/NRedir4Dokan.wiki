[ネットワークケーブルを用いたカーネルデバッグ接続の設定手順](http://blogs.msdn.com/b/jpwdkblog/archive/2012/12/27/10380917.aspx)

[.symfix (Set Symbol Store Path)](https://msdn.microsoft.com/en-us/library/windows/hardware/ff565400(v=vs.85).aspx)

```
ed nt!kd_ihvdriver_mask 4
.symfix+ C:\DL\Symbols
.sympath+ C:\Git\NRedir4Dokan\sys\objfre_win7_x86\i386
.lsrcpath+ C:\Git\NRedir4Dokan\sys
.reload
```
