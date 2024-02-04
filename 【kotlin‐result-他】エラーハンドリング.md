# 🟩  速習
## 🟡 非同期処理中のエラーハンドリング
Coroutineでのエラーハンドリングは、CoroutineExceptionHandlerを使用することで実現できます。  
 
```kotlin
val exceptionHandler = CoroutineExceptionHandler { _, exception ->
        println("非同期処理中にエラー: ${exception.localizedMessage}")
    }

    GlobalScope.launch(exceptionHandler) {
        // 非同期での処理
        println("非同期処理開始")
        throw RuntimeException("エラーが発生しました")
    }

    Thread.sleep(2000)
    println("main関数終了")
}
```
CoroutineExceptionHandlerを定義し、それをlaunchメソッドに渡しています。  
このハンドラ内で、エラー情報を取得してログに出力しています。  
このコードを実行すると、次のような出力結果が得られます。  
非同期処理開始時にメッセージが出力され、その後に非同期処理中のエラーメッセージが表示されます。  
最後に、メイン関数の終了メッセージが表示されます。  
  
```
非同期処理開始
非同期処理中にエラー: エラーが発生しました
main関数終了
```
  
このように、KotlinのCoroutineを使用する場合、エラーハンドリングにはCoroutineExceptionHandlerが必要です。  
これを活用することで、非同期処理中に発生したエラーを効果的にキャッチし、適切な処理を行うことができます。  
  
    
  
.
## 🟡ライブラリ：【kotlin-result】
https://github.com/michaelbull/kotlin-result  
[kotlin-result 入門](https://blog.nnn.dev/entry/2023/06/22/110000)  
[Kotlin における型の世界と エラーハンドリング / Type World and Error Handling in Kotlin](https://speakerdeck.com/makomakok/type-world-and-error-handling-in-kotlin)  
### 💎build.gradle追加
```kotlin
val result_version = "1.1.18"
    implementation("com.michael-bull.kotlin-result:kotlin-result:$result_version")
```
  
  
. 
### 🚨エラーを返す ＋ 取り出すとき
Ok は成功値、 Err 失敗値を表すクラスで、それぞれ Result を継承しています。

利用側は、 Result のインタフェースを使用し、**Ok か Err の型を確定させないとそれぞれ値を取り出すことができません**

```kotlin
enum class ErrorCode {
    ZERO_DIVISION_ERROR
}

fun div(a: Int, dividedBy: Int): Result<Int, ErrorCode> {
    return if (dividedBy == 0) {
        return Err(ErrorCode.ZERO_DIVISION_ERROR)
    } else {
        Ok(a / dividedBy)
    }
}

fun main() {
    when (val result = div(10, 0)) {
        is Ok -> println(result.value)
        is Err -> throw ArithmeticException()
    }
}
```
  
  
.  
### 💎【koltin-result】拡張関数が多数提供されている
👇例１👇
```kotlin
// findの結果がnullであれば NotFoundException に変換する
userRepository.find().toResultOr(::NotFoundException)

val value = div(10, 0)
    // 成功値のIntをBigDecimalに変換する
    .map { it.toBigDecimal() }
    // エラーコードを例外に変換する
    .mapError {
        when (it) {
            ErrorCode.ZERO_DIVISION_ERROR -> ArithmeticException()
        }
    }
    //  ResultがOkであれば値を取り出し、ErrであればThrowableをthrowする
    .getOrThrow()
```
  
.  
👇例１👇
https://speakerdeck.com/yuitosato/kotlin-functional-multi-error-handling
```kotlin
// ユーザー名を表すデータクラス
data class UserName(
    val value: String,
) {
    companion object {
        fun of(value: String): Result<UserName, IllegalArgumentException> {
            return value.let {
                if (it.isBlank()) {
                    Err(IllegalArgumentException("ユーザー名は必須です"))
                } else {
                    Ok(it)
                }
            }.andThen {
                if (it.length > 20) {
                    Err(IllegalArgumentException("ユーザー名は20文字以内で入力してください"))
                } else {
                    Ok(it)
                }
            }.map {
                UserName(it)
            }
        }
    }
}

// ユーザーコードを表すデータクラス
data class UserCode(
    val value: String,
) {
    companion object {
        fun of(value: String): Result<UserCode, IllegalArgumentException> {
            return value.let {
                if (it.isBlank()) {
                    Err(IllegalArgumentException("コードは必須です"))
                } else {
                    Ok(it)
                }
            }.andThen {　// 💡前の結果が、成功なら実行
                if (it.length > 20) {
                    Err(IllegalArgumentException("コードは20文字以内で入力してください"))
                } else {
                    Ok(it)
                }
            }.map { // 💡前の結果が、成功した場合に変換関数を適用して新しい Result を生成
                UserCode(it)
            }
        }
    }
}

// ユーザーを表すデータクラス
data class User(
    val name: UserName,
    val code: UserCode,
)

// CSVの行を表すデータクラス
data class Row(
    val userName: String,
    val code: String,
)

// CSVの行リストをユーザーオブジェクトリストに変換する拡張関数
fun List<Row>.toUsers(): List<Result<User, List<IllegalArgumentException>>> {
    return this.map { row ->
　　　　// ユーザー名とユーザーコードをそれぞれバリデーションし、結果をResult型で取得
        val userNameResult = UserName.of(row.userName)
        val userCodeResult = UserCode.of(row.code)
       // 💡zip: 複数の Result をまとめて、すべてが成功した場合に処理を行う関数
        zip(
            { userNameResult },
            { userCodeResult },
            { userName, userCode -> User(userName, userCode) }
        // 💡mapError：エラーを変換するために使用される
        ).mapError { getAllErrors(userNameResult, userCodeResult) }　// 💡getAllErrors 関数がエラーをまとめるために利用
    }
}

fun main(rows: List<Row>) {
    rows
        .toUsers()
        .partition() // 💡List<Result<T, E>> を Pair<List<Ok<T>>, List<Err<E>>> に分割するための便利なメソッド。成功と失敗のリストを分けて取得
        .let { (oks, errs) ->
            if (errs.isNotEmpty()) {
                throw IllegalArgumentException(
                    errs
                        .flatten()
                        .map { it.message }
                        .joinToString("\n")
                )
            } else {
                userRepository.save(oks)
            }
        }
}
```
 
  
.
# 🟩  例外の種類

https://jp-seemore.com/app/14686/#toc5
主に次の2つの例外のカテゴリがあります。

🛑Kotlinには、「チェックされた例外がない」
* 検査例外（Checked Exception）  
　　→ IOException、NoSuchMethodException、ClassNotFoundException  
* 実行時例外（Runtime Exception）  
　　→ NullPointerException, ArithmeticException, ArrayIndexOutOfBoundsException  
  
検査例外は、コンパイラによってその存在が検出される例外であり、明示的にキャッチしないとコンパイルエラーが発生する可能性があります。
  
これに対して、実行時例外は、コンパイル時には検出されないが、実行中に問題が発生した場合にスローされる例外（🛑Kotlinは全部コッチ）です。  
  
🚨実行してみないとわからないエラー（実行時例外）のみ。  
    
  
.
# 🟩 TRY-CATCH構文の基本
アプリケーションが予期せぬエラーでクラッシュすることを防ぐことができます。  
  
## 🟡 例１
```kotlin
fun main() {
    val file = File("example.txt")
    val reader = file.bufferedReader()

    try {
        val content = reader.readLine()
        println(content)
    } catch (e: Exception) {
        println("ファイルの読み込みに失敗しました: ${e.message}")
    } catch (e: Exception) {
        println("エラーが発生しました。")
        println("エラーメッセージ: ${e.message}")
        println("エラーの型: ${e::class.qualifiedName}")
        e.printStackTrace()
    } finally {
        reader.close()
        println("ファイルをクローズしました。")
    }
}

```
  
## 🟡 例２
```kotlin
// カスタム例外クラスの定義
class CustomException(val errorCode: Int, message: String) : Exception(message)

// 使用例
fun checkValue(value: Int) {
    if (value < 0) {
        throw CustomException(1001, "値が負の数です")
    }
}

fun main() {
    try {
        checkValue(-5)
    } catch (e: CustomException) {
        println("エラーコード: ${e.errorCode}、メッセージ: ${e.message}")
    }
}
```
  
  
  
## 🟡 TRY-WITH-RESOURCESの使用法
Kotlinでは、Javaと同様にtry-with-resourcesという機能を利用することができます。  
この機能を使用すると、リソースの自動クローズをサポートするオブジェクト（CloseableやAutoCloseableを実装したオブジェクト）を効率的に扱うことができます。  

下記のサンプルコードでは、try-with-resourcesを使用してファイルの読み取りを行っています。  
   
```kotlin
import java.io.File

fun main() {
    val file = File("example.txt")

    file.bufferedReader().use { reader ->
        val content = reader.readLine()
        println(content)
    }
}
```
このコードでは、use関数を使用して、ファイルの読み取りを行い、読み取りが完了したら自動的にファイルをクローズしています。  
  
もし途中でエラーが発生しても、use関数がファイルのクローズ処理を自動的に行ってくれるため、安心してリソースの取り扱いができます。  
  
    
  
.
# 🟩  カスタム例外のつくり方
Kotlinでは、例外をキャッチした後に再度その例外をスローできる（再スロー）。  
再スローは、キャッチした例外をさらに上の階層に伝播させる際に使用。  
 
また、一つの例外が別の例外の原因となることもあり、これを「例外チェーン」と呼びます。  

以下の例では、💡Level1Exception がスローされた場合にそれをキャッチして、Level2Exceptionをスロー

```kotlin
class BadRequestExcetpion(val httpStatusCode: String, msg: String? = null): RuntimeException(msg)

class Level1Exception(message: String): Exception(message)
class Level2Exception(cause: Throwable): Exception(cause)

fun level1Function() {
    throw Level1Exception("Level1のエラー")
}

fun level2Function() {
    try {
        level1Function()
    } catch (e: Level1Exception) { 💡
        throw Level2Exception(e)  💡
    }
}

fun main() {
    try {
        level2Function()
    } catch (e: Level2Exception) {
        println("捕捉されたエラー: ${e.javaClass.simpleName}")
        println("原因となったエラー: ${e.cause?.javaClass?.simpleName}")
    }
}
```
  
    
  
.
# 🟩 拡張関数とエラーハンドリング 
Kotlinには拡張関数という非常に便利な機能があります。  
これを利用することで、**既存のクラスに新しい関数を追加**することができます。  
  
今回は、この拡張関数とエラーハンドリングの組み合わせについて説明します。

## 🟡 拡張関数の基本的な使い方
StringクラスにtoIntOrNullWithHandlingという拡張関数を追加
```kotlin
fun String.showLength(): Int {
    return this.length
}

fun main() {
    val word = "Kotlin"
    println(word.showLength())  // 6と表示される
}
```
  
  
  

## 🟡 拡張関数の中でエラーハンドリングを行う例
StringクラスにtoIntOrNullWithHandling という拡張関数を追加している  
文字列を整数に変換しようとしますが、変換が失敗した場合はnullを返している  
  
```kotlin
fun String.toIntOrNullWithHandling(): Int? {
    return try {
        this.toInt()
    } catch (e: NumberFormatException) {
        null
    }
}

fun main() {
    val validNumber = "123"
    val invalidNumber = "abc"

    println(validNumber.toIntOrNullWithHandling())  // 123と表示される
    println(invalidNumber.toIntOrNullWithHandling())  // nullと表示される
}
```
  
  
.  
## 🟡 非同期処理中のエラーハンドリング
Coroutineでのエラーハンドリングは、CoroutineExceptionHandlerを使用することで実現できます。  
 
```kotlin
val exceptionHandler = CoroutineExceptionHandler { _, exception ->
        println("非同期処理中にエラー: ${exception.localizedMessage}")
    }

    GlobalScope.launch(exceptionHandler) {
        // 非同期での処理
        println("非同期処理開始")
        throw RuntimeException("エラーが発生しました")
    }

    Thread.sleep(2000)
    println("main関数終了")
}
```
CoroutineExceptionHandlerを定義し、それをlaunchメソッドに渡しています。  
このハンドラ内で、エラー情報を取得してログに出力しています。  
このコードを実行すると、次のような出力結果が得られます。  
非同期処理開始時にメッセージが出力され、その後に非同期処理中のエラーメッセージが表示されます。  
最後に、メイン関数の終了メッセージが表示されます。  
  
```
非同期処理開始
非同期処理中にエラー: エラーが発生しました
main関数終了
```
  
このように、KotlinのCoroutineを使用する場合、エラーハンドリングにはCoroutineExceptionHandlerが必要です。  
これを活用することで、非同期処理中に発生したエラーを効果的にキャッチし、適切な処理を行うことができます。  
  
    
  
.
# 🟩 ライブラリを使用したエラーハンドリング   

## 🟡ライブラリ：【Either（Arrow）】
【io.arrow-kt:arrow-core】ライブラリのインストール
https://arrow-kt.io/
```kotlin
implementation("io.arrow-kt:arrow-core:0.13.2")
```
  
💡慣習として・・・  

* Left: Error
* Right: Success  
  
```kotlin
import arrow.core.Either
import arrow.core.left
import arrow.core.right

fun divide(a: Int, b: Int): Either<String, Int> {
    return if (b == 0) {
        "0で割ることはできません".left()
    } else {
        (a / b).right()
    }
}

fun main() {
    val result = divide(10, 2)
    when (result) {
        is Either.Left -> println(result.value)
        is Either.Right -> println(result.value)
    }
}
```
  
  
## 🟡Kotlin 標準：【Result型】
Kotlinには、「Result」という型があり、これを使うと戻り値としてエラーを返すことができる。  
Result型は、成功時の値もしくは失敗時の例外を保持する。  
  
※特にインストールするものなし   
  
### 🚨【方法１】エラーを返すとき
```kotlin
fun safeDivide(a: Int, b: Int): Result<Int> {
    return try {
        Result.success(a / b)
    } catch (e: ArithmeticException) {
        Result.failure(e)
    }
}
```
  
  
### 💎エラーを ”取り出す” とき
```kotlin
val result = safeDivide(10, 0)
if (result.isSuccess) {
    println("成功! 結果は: ${result.getOrNull()}")
} else {
    println("失敗! エラー: ${result.exceptionOrNull()?.message}")
}
```
  
   
.  
### 🚨【方法２】エラーを返す ＋ 取り出すとき
```kotlin

// 返す
val result: Result<String> = runCatching { functionThatMightThrow() }

// 取り出す
val value: String = result.getOrElse { "default" }

```
  
  
.  
## 🟡ライブラリ：【kotlin-result】
https://github.com/michaelbull/kotlin-result  
[kotlin-result 入門](https://blog.nnn.dev/entry/2023/06/22/110000)  
[Kotlin における型の世界と エラーハンドリング / Type World and Error Handling in Kotlin](https://speakerdeck.com/makomakok/type-world-and-error-handling-in-kotlin)  

### 🚨エラーを返す ＋ 取り出すとき
Ok は成功値、 Err 失敗値を表すクラスで、それぞれ Result を継承しています。

利用側は、 Result のインタフェースを使用し、**Ok か Err の型を確定させないとそれぞれ値を取り出すことができません**

```kotlin
enum class ErrorCode {
    ZERO_DIVISION_ERROR
}

fun div(a: Int, dividedBy: Int): Result<Int, ErrorCode> {
    return if (dividedBy == 0) {
        return Err(ErrorCode.ZERO_DIVISION_ERROR)
    } else {
        Ok(a / dividedBy)
    }
}

fun main() {
    when (val result = div(10, 0)) {
        is Ok -> println(result.value)
        is Err -> throw ArithmeticException()
    }
}
```
  
  
.  
### 💎【koltin-result】拡張関数が多数提供されている
👇例１👇
```kotlin
// findの結果がnullであれば NotFoundException に変換する
userRepository.find().toResultOr(::NotFoundException)

val value = div(10, 0)
    // 成功値のIntをBigDecimalに変換する
    .map { it.toBigDecimal() }
    // エラーコードを例外に変換する
    .mapError {
        when (it) {
            ErrorCode.ZERO_DIVISION_ERROR -> ArithmeticException()
        }
    }
    //  ResultがOkであれば値を取り出し、ErrであればThrowableをthrowする
    .getOrThrow()
```
  
.  
👇例１👇
https://speakerdeck.com/yuitosato/kotlin-functional-multi-error-handling
```kotlin
// ユーザー名を表すデータクラス
data class UserName(
    val value: String,
) {
    companion object {
        fun of(value: String): Result<UserName, IllegalArgumentException> {
            return value.let {
                if (it.isBlank()) {
                    Err(IllegalArgumentException("ユーザー名は必須です"))
                } else {
                    Ok(it)
                }
            }.andThen {
                if (it.length > 20) {
                    Err(IllegalArgumentException("ユーザー名は20文字以内で入力してください"))
                } else {
                    Ok(it)
                }
            }.map {
                UserName(it)
            }
        }
    }
}

// ユーザーコードを表すデータクラス
data class UserCode(
    val value: String,
) {
    companion object {
        fun of(value: String): Result<UserCode, IllegalArgumentException> {
            return value.let {
                if (it.isBlank()) {
                    Err(IllegalArgumentException("コードは必須です"))
                } else {
                    Ok(it)
                }
            }.andThen {　// 💡前の結果が、成功なら実行
                if (it.length > 20) {
                    Err(IllegalArgumentException("コードは20文字以内で入力してください"))
                } else {
                    Ok(it)
                }
            }.map { // 💡前の結果が、成功した場合に変換関数を適用して新しい Result を生成
                UserCode(it)
            }
        }
    }
}

// ユーザーを表すデータクラス
data class User(
    val name: UserName,
    val code: UserCode,
)

// CSVの行を表すデータクラス
data class Row(
    val userName: String,
    val code: String,
)

// CSVの行リストをユーザーオブジェクトリストに変換する拡張関数
fun List<Row>.toUsers(): List<Result<User, List<IllegalArgumentException>>> {
    return this.map { row ->
　　　　// ユーザー名とユーザーコードをそれぞれバリデーションし、結果をResult型で取得
        val userNameResult = UserName.of(row.userName)
        val userCodeResult = UserCode.of(row.code)
       // 💡zip: 複数の Result をまとめて、すべてが成功した場合に処理を行う関数
        zip(
            { userNameResult },
            { userCodeResult },
            { userName, userCode -> User(userName, userCode) }
        // 💡mapError：エラーを変換するために使用される
        ).mapError { getAllErrors(userNameResult, userCodeResult) }　// 💡getAllErrors 関数がエラーをまとめるために利用
    }
}

fun main(rows: List<Row>) {
    rows
        .toUsers()
        .partition() // 💡List<Result<T, E>> を Pair<List<Ok<T>>, List<Err<E>>> に分割するための便利なメソッド。成功と失敗のリストを分けて取得
        .let { (oks, errs) ->
            if (errs.isNotEmpty()) {
                throw IllegalArgumentException(
                    errs
                        .flatten()
                        .map { it.message }
                        .joinToString("\n")
                )
            } else {
                userRepository.save(oks)
            }
        }
}
```
 
  
.
# 🟩  Kotlinでのエラーハンドリング: ベストプラクティス
https://zenn.dev/loglass/articles/try-using-kotlin-result#kotlin-result-%E4%BB%A5%E5%A4%96%E3%81%AE%E9%81%B8%E6%8A%9E%E8%82%A2

```kotlin
sealed class Result<out T> {
    data class Success<out T>(val value: T) : Result<T>()
    data class Failure(val error: Throwable) : Result<Nothing>()

    fun <R> map(transform: (T) -> R): Result<R> = when (this) {
        is Success -> Success(transform(value))
        is Failure -> this
    }
}

fun divide(a: Int, b: Int): Result<Int> {
    return if (b == 0) {
        Result.Failure(ArithmeticException("0での除算はできません"))
    } else {
        Result.Success(a / b)
    }
}

val result = divide(10, 2)
when (result) {
    is Result.Success -> println("結果: ${result.value}")
    is Result.Failure -> println("エラー: ${result.error.message}")
}
```  

  
  
## 🟡　エラーハンドリングの設計ポイント3つ
エラーハンドリングの際の一般的な設計ポイントを紹介します。

***

1. ユーザーエクスペリエンスを第一に考える：  
　　　👉 エラーメッセージはユーザーにわかりやすく、そしてアクションを伴うものにする。  
2. ロギング：  
　　　👉 エラーが発生した際の詳細情報をログに残す。
3. リトライの考慮：  
　　　👉 一時的なエラーの場合、自動的にリトライする仕組みを持たせる。

***

  
これらのポイントを取り入れたサンプルコードの一部を紹介します。

 
```kotlin
```
  
    
  
.
# 🟩    
```kotlin
```

  
  
## 🟡

 
```kotlin
```
  
    
  
.
# 🟩    
```kotlin
```

  
  
## 🟡

 
```kotlin
```
  
    
  
.
# 🟩   
```kotlin
``` 

  
  
## 🟡

 
```kotlin
```
  
    
  
.
# 🟩   
```kotlin
``` 

  
  
## 🟡

 
```kotlin
```
  
    
  
.
# 🟩   
```kotlin
``` 

  
  
## 🟡

 
```kotlin
```
  
    
  
.










































































































































































