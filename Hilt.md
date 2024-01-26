# 🟩 Hiltの解説（公式）
https://developer.android.com/training/dependency-injection/hilt-android?hl=ja#hilt-and-dagger
  
  
# 🟩 Hiltの導入
※事前に**KSPを導入**しておく 
https://developer.android.com/training/dependency-injection/hilt-android?hl=ja  

## 🟡app / build.gradle
```kotlin

    // TODO: 🚨Composeで使用するときは、**「2.48以上」**にしないとエラーがになる
    val hilt_version = "2.48"
    implementation("com.google.dagger:hilt-android:$hilt_version")
    ksp("com.google.dagger:hilt-android-compiler:$hilt_version")
    implementation("androidx.hilt:hilt-navigation-compose:1.1.0")

```
  
  
## 🟡proj / build.gradle
```kotlin
plugins {
    id("com.android.application") version "8.2.0" apply false
    id("org.jetbrains.kotlin.android") version "1.9.0" apply false
    id("com.google.dagger.hilt.android") version "2.48" apply false 👈追加
    id("com.google.devtools.ksp") version "1.9.0-1.0.12"
}

```
  
 　
## 🟩 Applicationクラスを追加する
```kotlin
@HiltAndroidApp
class JetTodoApp : Application() {
}

```
  
  
## 🟡Manifestにも追加
```kotlin
    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.JetTodo2"
        tools:targetApi="34"
        android:name=".JetTodoApp">　👈追加
```
  
  
# 🟩 クラス名の上にアノテーションの追加
* `@AndroidEntryPoint`
  * Activity
  * Fragment
  * View
  * Service
  * BroadcastReceiver
* `@HiltViewModel`
  * ViewModel 
* `@Module`、`@InstallIn(XxxxComponent::class)`
  *  XxxxModuleクラス（インスタンスの作成方法を知らせるクラス※後述）
* `@EntryPoint`、`@InstallIn(XxxxComponent::class)`
  * Hilt でサポートされていないクラスにDIする場合に使用（例：[コンテンツ プロバイダ](https://developer.android.com/guide/topics/providers/content-providers?hl=ja)）
  
  
## 🟡
  
  
# 🟩 @Module（Hiltモジュール） / モジュール内で使用するアノテーション
https://developer.android.com/training/dependency-injection/hilt-android?hl=ja#hilt-modules  
  
## 🟡`@Module`　が 必要なのは、以下の2つのケース
  
* インターフェースの場合  
　　　→ コンストラクタ インジェクションができない（作り方しらない）ため、DIするには作り方を教える必要がある  
　　　→  `@Binds` を使用  
　　　→ 例： Room使用時の Repository/RepositoryImpl  
  
.  
* 外部ライブラリのクラスなど、自分が所有していない型の場合  
　　　→ コンストラクタ インジェクションができない（作り方しらない）ため、DIするには作り方を教える必要がある    
　　　→  `@Provides` を使用  
　　　→ 例： Room, Retrofit, Moshiなどのライブラリのインスタンス生成  
  
  
.
## 🟡
  
# 🟩  
  
  
## 🟡 
 
```kotlin
```
  
    
  
.
# 🟩
  
  
  
## 🟡 
 
```kotlin
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```kotlin
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```kotlin
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```kotlin
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```kotlin
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```kotlin
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```kotlin
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```kotlin
```
  
    
  
.
