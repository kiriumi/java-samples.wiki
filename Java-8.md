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

allMatch(Predicate)：boolean：すべての要素が条件に一致するか
anyMatch(Predicate)：boolean：いずれかの要素が条件に一致するか
collect(Collector)：要素を集めた配列？
concat(Stream, Stream)：引数のStreamを連結したStreamを返す
count()：要素数を返す
distinct()：重複した要素を除く
filter(Predicate)：条件を満たす要素のみ残す
findAny()：？
findFirst()：条件を満たす？
flatMap(Function, Stream)：要素の値を置換する
forEach(Consumer)：for文を実施
forEachOrdered(Consumer)：forEach → ソート
generate(Supplier)：Streamを作成する
iterator(T, UnaryOperator)：
limit(long)：指定した要素数に切詰めたStreamを返す
map(Function)：要素の値を置き換える
max(Comparator)：最大の要素を返す
min(Comparator)：最小の要素を返す
moneMatch(Predicate)：条件を満たす要素が存在しないかチェック
peek(Consumer)：Streamをまんま返す＋指定のConsumerを実施
reduce(BinaryOperator)：要素を減らす？
skip(long)：指定した数の要素を破棄し、残りの要素のStreamを返す
sorted()：指定のソートを行ったStreamを返す
sorted(Comparator)：指定のソートを行ったStreamを返す


## Optional
* Null安全の実現（Nullをコンパイルエラーで発見する）

## Default in Interface
* 既存の実装クラスに影響を与えず、インターフェースを拡張

## String.join
* 文字列を指定の区切り文字で結合