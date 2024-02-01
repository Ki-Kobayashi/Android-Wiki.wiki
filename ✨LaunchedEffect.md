🟨参考
https://zenn.dev/kaleidot725/books/jetpack-compose-sideeffect-samples/viewer/1-jc-side-effects

## 🟩 LaunchedEffectとは
Composable関数内で suspend function を呼び出すには、[LaunchedEffect](https://developer.android.com/reference/kotlin/androidx/compose/runtime/package-summary#LaunchedEffect(kotlin.Any,kotlin.coroutines.SuspendFunction1)) を使うことで実現できます。  
  
LaunchedEffect は**表示時に Coroutines が起動**され、**非表示になったタイミングで"キャンセル"**が行われます。  
また、**指定した key が変更になった際には一度キャンセル**され、新たにCoroutinesが起動されます。  
  
例えば、snackbarを表示する[SnackbarHostState](https://developer.android.com/reference/kotlin/androidx/compose/material/SnackbarHostState)の[showSnackbar](https://developer.android.com/reference/kotlin/androidx/compose/material/SnackbarHostState#showSnackbar(kotlin.String,kotlin.String,androidx.compose.material.SnackbarDuration)) はsuspend functionになっており、Coroutines内で呼び出す必要があります。  
  
LaunchedEffectは以下のように定義されており、  
  
* LaunchedEffectを識別するための**「キー」**
* LaunchedEffect入場時に起動するコルーチンで実行する**「サスペンド関数」**  
  
を渡せるようになっています。    
  
## 🟡 LaunchedEffectの定義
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
## 🟡 使用例１
```kotlin
LaunchedEffect(key) {
    // コンポジションに入場した時、または再コンポジションした時に実行したい処理をサスペンド関数内で呼び出す
    popUpMenu()
}
```
  
## 🟡 使用例２
```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
private fun EditTaskScreen(
    uiState: EditTaskViewModel.UiState,
    back: () -> Unit,
    loadData: () -> Unit,
    changeIdle: () -> Unit,
    updateTask: (String, String) -> Unit,
    showDeleteDialog: () -> Unit,
    deleteTask: () -> Unit,
) {
    // TODO: 「by」で書くと、.valueに直接アクセスできる（titleだけで中身の取得が可能）。
    //  　　　「＝」で書くと、title.valueのように、「.value」とつけないと中身にアクセスできない
    var title by rememberSaveable { mutableStateOf("") }
    var description by rememberSaveable { mutableStateOf("") }
    var menuExpandedState by rememberSaveable { mutableStateOf(false) }

    // 💎【SnackBarの表示:設定】やり方１：　下記2行が各Composable（主に表示したい画面のComposable）に必要
    val snackbarHostState = remember { SnackbarHostState() }
    // 💎 LaunchedEffectを使用しない場合は、以下が必要
    // val scope = rememberCoroutineScope()
    val context = LocalContext.current

    // TODO: 状態（uiState）によって見た目を出し分ける：when使用
    Scaffold(・・・)

    // 👇👇👇　状態（uiState）によって、処理する内容を出し分ける👇👇👇
    LaunchedEffect(uiState) {
        when (uiState) {
            EditTaskViewModel.UiState.Initial -> {
                loadData()
            }

            EditTaskViewModel.UiState.Loading -> {}

            is EditTaskViewModel.UiState.LoadSuccess -> {
                //LoadSuccessステートに変化したら、ステートに格納されたTaskを画面にセットし、Idle状態へ変更
                title = uiState.task.title
                description = uiState.task.description
                changeIdle()
            }

            is EditTaskViewModel.UiState.LoadError -> {}

            is EditTaskViewModel.UiState.InputError -> {
                // 💎入力値エラーステートに変化したら、スナックバー表示 ＋ Idle状態へ変更
                // 💎TODO: 【SnackBarの表示】
                snackbarHostState.showSnackbar(message = uiState.errMessage)
                // 💎TODO: 【非同期内でstringリソース値を呼ぶ方法👇】　@Composable内でないため、stringResorcesは使用不可
//                snackbarHostState.showSnackbar(message = context.getString(R.string.xxx_xxx))
                changeIdle()
            }

            is EditTaskViewModel.UiState.Idle -> {}
            // Task更新時
            EditTaskViewModel.UiState.UpdateInProgress -> {}
            EditTaskViewModel.UiState.UpdateSuccess -> {
                back()
            }

            is EditTaskViewModel.UiState.UpdateError -> {
                // 更新失敗ステートに変化したら、スナックバー表示
                snackbarHostState.showSnackbar(message = uiState.err.toString())
                changeIdle()
            }
            // 削除ダイアログ表示時
            is EditTaskViewModel.UiState.ConfirmDelete -> {}
            // Task削除時
            EditTaskViewModel.UiState.DeleteInProgress -> {}
            EditTaskViewModel.UiState.DeleteSuccess -> {
                back()
                snackbarHostState.showSnackbar(message = context.getString(R.string.deleted_task_sccess))
            }

            is EditTaskViewModel.UiState.DeleteError -> {
                snackbarHostState.showSnackbar(message = uiState.err.toString())
                changeIdle()
            }

        }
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


