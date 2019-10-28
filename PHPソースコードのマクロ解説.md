
## 基本

### `ZEND_METHOD`
例
```
ZEND_METHOD(FFI, cdef)
```

`zim_[クラス名]_[メソッド名]`という関数名に変換する。
クラス名がnamespace代わりになって、名前の衝突を防いでいる。

gdbでbreakpointを設定する時は
```
gdb> break zim_FFI_cdef
```

### `ZEND_FUNCTION`
例
```
static ZEND_FUNCTION(strcmp);
```

`zif_[関数名]`というCの関数名に変換する。

gdbでbreakpointを設定する時は
```
gdb> break zif_strcmp
```
~