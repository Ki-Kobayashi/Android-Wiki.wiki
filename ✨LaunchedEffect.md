🟨参考
https://zenn.dev/kaleidot725/books/jetpack-compose-sideeffect-samples/viewer/1-jc-side-effects

## 🟩 LaunchedEffectとは
LaunchedEffectは以下のように定義されており、  
  
* LaunchedEffectを識別するための**「キー」**
* LaunchedEffect入場時に起動するコルーチンで実行する**「サスペンド関数」**  
  
を渡せるようになっています。    
  
```kotlin
@Composable
@NonRestartableComposable
@Suppress("ArrayReturn")
@OptIn(InternalComposeApi::class)
fun LaunchedEffect(
    vararg keys: Any?,
    block: suspend CoroutineScope.() -> Unit
) {
    val applyContext = currentComposer.applyCoroutineContext
    remember(*keys) { LaunchedEffectImpl(applyContext, block) }
}
```
  
LaunchedEffectは上記の定義にしたがって、以下のような任意のタイミングでコルーチンを起動し、サスペンド関数を実行したい場面で利用されます。  
  
* コンポジションに入場した時  
* または再コンポジションした時  
  
に実行したい処理をサスペンド関数内で呼び出す
```kotlin
LaunchedEffect(key) {
    // コンポジションに入場した時、または再コンポジションした時に実行したい処理をサスペンド関数内で呼び出す
    popUpMenu()
}
```
  
## 🟩 LaunchedEffectの仕組みを理解する
LaunchedEffectでは、上記の定義により渡される引数を利用して、  
  
* 入場時
* 退場時
* 再コンポジション時  
  
に以下のような動作をする仕組みになっています。  
  
  
| タイミング         | 動作                                                                                                                               | 
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------- | 
| 入場時             | コルーチンを起動し指定したサスペンド関数の処理が実行される                                                                         | 
| 退場時             | コルーチンが起動中であればキャンセルされる                                                                                         | 
| 再コンポジション時 | 再コンポジション時に新しいキーが指定されたら、古いキーで実行したコルーチンをキャンセルされ、新しいキーのためのコルーチンを起動する | 


