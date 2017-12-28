### Java 8 new functions
## ラムダ式

<table>
  <tr>
    <td>Consumer</td>
    <td>void accept(T)</td>
    <td>T -> </td>
  </tr>
  <tr>
    <td>BiConsumer</td>
    <td>void accept(T, U)</td>
    <td>(T, U) -> </td>
  </tr>
  <tr>
    <td>Supplier</td>
    <td>T get()</td>
    <td>() -> return T</td>
  </tr>
  <tr>
    <td>Function<T, R></td>
    <td>R apply(T)</td>
    <td>T -> return R</td>
  </tr>
  <tr>
    <td>BiFunction<T, U, R></td>
    <td>R apply(T, U)</td>
    <td>T, U -> return R</td>
  </tr>
  <tr>
    <td>UnaryOperator<T></td>
    <td>T apply(T)</td>
    <td>T -> return T</td>
  </tr>
  <tr>
    <td>BinaryOperator<T></td>
    <td>T apply(T, T)</td>
    <td>T, T -> return T</td>
  </tr>
  <tr>
    <td>Predicate<T></td>
    <td>boolean test(T)</td>
    <td>T -> return t/f</td>
  </tr>
  <tr>
    <td>Bipredicate<T></td>
    <td>bookean test(T, U)</td>
    <td> T, U -> return t/f</td>
  </tr>
</table>


## Stream API
* for文をObject指向（メッセージング）で実施するための手法

## Optional
* Null安全の実現（Nullをコンパイルエラーで発見する）

## Default in Interface
* 既存の実装クラスに影響を与えず、インターフェースを拡張

## String.join
* 文字列を指定の区切り文字で結合