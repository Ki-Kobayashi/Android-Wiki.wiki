## 🟩 @Immutable
* 利用するクラスが、絶対不変である場合に利用(すべてのpropがval)
* compose compiler が変更はないということを理解して recompose がスキップされる

## 🟩 @Stable
* 内部にState等を保持していて絶対不変とは言えない場合に利用（var）
* 値の更新をcomposeに通知しながら、recomposeを減らしてUIの更新を行う
  
  ※Interfaceも安定していないとみなされる