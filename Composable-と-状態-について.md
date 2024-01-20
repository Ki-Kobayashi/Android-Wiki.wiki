https://qiita.com/satoru_pripara/items/a62252d7aa6cc1d7aa90#%E5%85%AC%E5%BC%8F%E5%AE%9F%E8%A3%85%E4%BE%8B

## 🟩 公式実装例
さまざまなパターンのアーキテクチャによるAndroidアプリ(kotlin)の実装例を格納したGoogle公式リポジトリ

[android/architecture-samples](https://github.com/android/architecture-samples)
UI・マテリアルデザインのサンプルアプリ

[android/compose-samples](https://github.com/android/compose-samples)
Jetpackを利用したサンプル

[android/sunflower](https://github.com/android/sunflower)
上級編 [android/architecture-components-samples/GithubBrowserSample/](https://github.com/android/architecture-components-samples/tree/master/GithubBrowserSample)
ネットワークへのアクセスや認証など、実際にストアで公開されるアプリに近い機能を備えたアプリ

[android/nowinandroid](https://github.com/android/nowinandroid)
  
  
## 🟩 公式UIガイドライン
[Introducing the Android Design Hub: The ultimate resource for building exceptional user interfaces across all form factors](https://android-developers.googleblog.com/2023/05/introducing-android-ui-design-hub.html?m=1)

[Material Design (3)](https://m3.material.io/)
[androidx.compose.material3](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary#ModalNavigationDrawer(kotlin.Function0,androidx.compose.ui.Modifier,androidx.compose.material3.DrawerState,kotlin.Boolean,androidx.compose.ui.graphics.Color,kotlin.Function0))

  
  
## 🟩 その他、実装例
アーキテクチャ、UI(Jetpack Compose)の参考など
[kliment-jonceski/JetPackPlaygroundApp](https://github.com/kliment-jonceski/JetPackPlaygroundApp/blob/master/JetPackPlaygroundApp/app/src/main/java/joncheski/kliment/com/jetpackplaygroundapp/ui/datastoreactivity/DataStoreViewModel.kt)
  
  
## 🟩 Intent
特定のアクションをリクエストする時に使用できる、メッセージングオブジェクトのこと。  
例えば別の画面を開きたい時に、「開いている画面に対して別の画面を開いてください」とアプリにメッセージとして伝えることで、別の画面を開ける。 
  
今回は基本的な使い方として、以下がある
* 「Activityを起動する」
* 「Serviceを起動する」
* 「ブロードキャストを配信する」
  

[【Androidアプリ開発】Intentとは、Intentの使い方とは。](https://techgrowup.net/2021/05/18/android-intent/)

[インテントとインテント フィルタ](https://developer.android.com/guide/components/intents-filters?hl=ja)
  
  
## 🟩 Jetpack Compose
Android版の
flutter, SwiftUIとでもいうべき、宣言的に簡潔にUIが記述できるライブラリ。https://qiita.com/kota_2402/items/7bbdd87be8024785e25b
[Compose でのレイアウト](https://developer.android.com/jetpack/compose/layout?hl=ja#responsive-layouts)
  
@Composableアノテーションのついた関数によって、宣言的にUIを構築する。  
バージョン２と３があるが（2023/7現在）、新しくアプリを作り始めるのであれば最新版を選択すべきだろう。  
  
[Compose でマテリアル 2 からマテリアル 3 に移行する](https://developer.android.com/jetpack/compose/designsystems/material2-material3?hl=ja#m2_2)
  
  
### 🟡基本の考え方
* 何か一つのパラメータが変更されたからといって全ての@Composable関数が再描画されるわけではない。  
　→　それだと膨大なコストがかかってしまう。  
* 一部の@Composable関数のみが再描画されることがありうる。
  →　それどころか、一つの@Composable関数の中のUI部品のうち、必要なUI部品のみが再描画の対象となり、他の部分は再描画されないということさえありうる。
  
* 再描画が終わらないうちにもう一度再描画の指示がされた場合は、終わっていなかった再描画はキャンセルされる。  
* 場合によっては、@Composable関数が UI アニメーションのフレームごとに実行され、一秒間に数百回も実行される可能性がある。  
  →　パフォーマンスが悪化する。

🛑そのため、@Composable関数のなかに「UIを描画する」以外の副作用は一切書くべきではない。  
例えば、共有の領域にある変数を変更するなど。  
そのような副作用が必要な場合は、@Composable関数のなかで直接行うのではなく、onClickなどのコールバックを@Composable関数に渡して行うようにする。
```kotlin
@Composable
@Deprecated("Example with bug")
fun ListWithBug(myList: List<String>) {
    var items = 0

    Row(horizontalArrangement = Arrangement.SpaceBetween) {
        Column {
            for (item in myList) {
                Text("Item: $item")
                items++ // 🛑【NG】避ける！カラム再構成の副作用
　　　　　　　　　👆remember または rememberAsSaveableという関数を用いて、
　　　　　　　　　　　　MutablState<T>という型の変数を設ければ、@Composable関数の中で状態管理をしても良い。
            }
        }
        Text("Count: $items")
    }
}
```

  
  
## 🟩 状態 State について
```kotlin
val mutableState = remember { mutableStateOf(default) }
// or
var value by remember { mutableStateOf(default) }
// or
val (value, setValue) = remember { mutableStateOf(default) }
```
  
remember関数を用いて、MutableStateという型の状態nameを保持。

🟡テキストフィールドにユーザーが何か入力すると、その文字によって表示を変える例
```kotlin
@Composable
fun HelloContent() {
   Column(modifier = Modifier.padding(16.dp)) {
       var name by remember { mutableStateOf("") }
       if (name.isNotEmpty()) {
           Text(
               text = "Hello, $name!",
               modifier = Modifier.padding(bottom = 8.dp),
               style = MaterialTheme.typography.h5
           )
       }
       OutlinedTextField(
           value = name,
           onValueChange = { name = it },
           label = { Text("Name") }
       )
   }
}
```
また、Androidで用いられるオブザーバブルな型から値を持ってきて、Composeで使うMutableStateへと簡単に変換する関数も用意されている:  
  
[Flow](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-flow/)の場合: [collectAsStateWithLifeCycle](https://developer.android.com/reference/kotlin/androidx/lifecycle/compose/package-summary)関数 または [collectAsState](https://developer.android.com/reference/kotlin/androidx/compose/runtime/package-summary)を使う。
[LiveData](https://developer.android.com/reference/kotlin/androidx/compose/runtime/livedata/package-summary?hl=ja)の場合: [observeAsState](https://developer.android.com/reference/kotlin/androidx/compose/runtime/livedata/package-summary?hl=ja#(androidx.lifecycle.LiveData).observeAsState(kotlin.Any))関数を使う。  
  
1. ステートフル：　@Composable関数内部で、rememberなどを用いて状態を持っている
2. ステートレス：　@Composable関数内部では状態を持たず、むしろ関数への引数として必要な値やクロージャーを渡して運用
　　　　　　　　　（例えばViewModelなど外側で状態管理など）
    
  
慣習として、表示内容は同じだが、ステートレスとステートフルな関数2つを用意する場合がある。↓

```kotlin
@Composable
fun HelloScreen() {
    var name by rememberSaveable { mutableStateOf("") }

    HelloContent(name = name, onNameChange = { name = it })
}

@Composable
fun HelloContent(name: String, onNameChange: (String) -> Unit) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text(
            text = "Hello, $name",
            modifier = Modifier.padding(bottom = 8.dp),
            style = MaterialTheme.typography.h5
        )
        OutlinedTextField(
            value = name,
            onValueChange = onNameChange,
            label = { Text("Name") }
        )
    }
}
```
  [状態と Jetpack Compose](https://developer.android.com/jetpack/compose/state?hl=ja)
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 
  
  
## 🟩 