# 🟩 
```kotlin
```
  

## 🟡公式
https://square.github.io/retrofit/  
  
  
.
## 🟡参考コード
https://developer.android.com/codelabs/basic-android-kotlin-compose-getting-data-internet?hl=ja#6
  
  
.
# 🟩 Retrofitの追加

🛑Retrofit を使用するには、Jsonコンバーターも必要になる（よく使用されるのは Moshi ）

## 🟡導入コード・バージョンの確認
**（コード）**  
https://square.github.io/retrofit/  
**（バージョン）**  
※下記の**ダウンロード項目の1行目末尾**に記載あり  
https://github.com/square/retrofit?tab=readme-ov-file#download  
  
 
.   
## 🟡導入バージョンの確認


🛑 **「lib.version.toml」を使用する場合は、下記ページを参考にする**  
https://github.com/Ki-Kobayashi/Android-Wiki/wiki/%E2%9C%A8%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AEVer%E7%AE%A1%E7%90%86%E3%81%AF%E3%80%8Clib.version.toml%E3%80%8D%E3%81%A7%EF%BC%81
  
  
```kotlin
    val retrofit_version = "2.9.0"
    implementation("com.squareup.retrofit2:retrofit:$retrofit_version")
    implementation("com.squareup.retrofit2:converter-moshi:$retrofit_version")

    val moshi_version = "1.14.0"
    implementation("com.squareup.moshi:moshi:$moshi_version")
    implementation("com.squareup.moshi:moshi-kotlin:$moshi_version")
    ksp("com.squareup.moshi:moshi-kotlin-codegen:$moshi_version")

   // Retrofit2でデバッグ用にログ出力するやつ
   // https://github.com/square/okhttp/tree/master/okhttp-logging-interceptor
   val okhttp_logging = "4.12.0"
   implementation("com.squareup.okhttp3:logging-interceptor:$okhttp_logging")

```
  
  
.
# 🟩 API_KEY　や BASE_URL を安全に管理する「secrets-gradle」も追加
  
[Secrets Gradle](https://github.com/Ki-Kobayashi/Android-Wiki/wiki/Secrets-Gradle)  
  
  
.
### 💡 app / build.gradleの上部
```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    // https://github.com/google/secrets-gradle-plugin/tree/main　
    id("com.google.android.libraries.mapsplatform.secrets-gradle-plugin")　👈追加
    id("com.google.devtools.ksp")
}
```
  
.
### 💎 proj / build.gradleの上部
```kotlin
buildscript {
    dependencies {
        classpath("com.google.android.libraries.mapsplatform.secrets-gradle-plugin:secrets-gradle-plugin:2.0.1") 👈追加
    }
}

plugins {
    id("com.android.application") version "8.2.0" apply false
    id("org.jetbrains.kotlin.android") version "1.9.22" apply false
    id("com.google.devtools.ksp") version "1.9.22-1.0.17" apply false
}

```
  

  
.
# 🟩 AndroidManifestから、インターネットを使用できるようにする
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">
    <uses-permission android:name="android.permission.INTERNET" /> 👈追加
```
  
  
.
# 🟩 Moduleを追加する

## 🟡【書き方１】
### 💡 【書き方１】MoshiModule.kt
```kotlin
import com.squareup.moshi.Moshi
import com.squareup.moshi.kotlin.reflect.KotlinJsonAdapterFactory
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.components.SingletonComponent
import retrofit2.converter.moshi.MoshiConverterFactory
import javax.inject.Singleton

@Module
@InstallIn(SingletonComponent::class)
class MoshiModule {
    @Provides
    @Singleton
    fun provideMoshi(): MoshiConverterFactory {
        val moshi = Moshi.Builder()
            .add(KotlinJsonAdapterFactory())
            .build()
        return MoshiConverterFactory.create(moshi)
    }
}
```

### 💡 【書き方１】RetrofitModule.kt
```kotlin
import com.example.udmnewsapiclient.BuildConfig
import com.example.udmnewsapiclient.data.api.NewsApiService
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.components.SingletonComponent
import retrofit2.Retrofit
import retrofit2.converter.moshi.MoshiConverterFactory
import javax.inject.Singleton


/**
 * Created by K.Kobayashi on 2022/05/19.
 */
@Module
@InstallIn(SingletonComponent::class)
object RetrofitModule {

    @Singleton
    @Provides
    fun provideRetrofit(moshiConverterFactory: MoshiConverterFactory): Retrofit {
        return Retrofit.Builder()
            .baseUrl(BuildConfig.BASE_URL)
            .addConverterFactory(moshiConverterFactory)
            .build()
    }

    @Singleton
    @Provides
    fun provideNewsApiService(retrofit: Retrofit): NewsApiService =
        retrofit.create(NewsApiService::class.java)
}


```
  
  
.
## 🟡 【書き方2】
### 📚 【書き方2】MoshiModule.kt
```kotlin
import com.squareup.moshi.Moshi
import com.squareup.moshi.kotlin.reflect.KotlinJsonAdapterFactory
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.components.SingletonComponent
import javax.inject.Singleton

/**
 * Created by K.Kobayashi on 2022/05/19.
 */
@Module
@InstallIn(SingletonComponent::class)
class MoshiModule {

        @Singleton
        @Provides
        fun provideMoshi(): Moshi {
                return Moshi.Builder()
                        .add(KotlinJsonAdapterFactory())
                        .build()
        }
}
```
### 📚 【書き方2】RetrofitModule.kt
```kotlin
import com.example.weatherapp.BuildConfig
import com.example.weatherapp.main.WeatherApiService
import com.squareup.moshi.Moshi
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.components.SingletonComponent
import retrofit2.Retrofit
import retrofit2.converter.moshi.MoshiConverterFactory
import javax.inject.Singleton


/**
 * Created by K.Kobayashi on 2022/05/19.
 */
@Module
@InstallIn(SingletonComponent::class)
object RetrofitModule {

        @Singleton
        @Provides
        fun provideRetrofit(moshi: Moshi): Retrofit {
                return Retrofit.Builder()
                        .baseUrl(BuildConfig.BASE_URL)
                        .addConverterFactory(MoshiConverterFactory.create(moshi))
                        .build()
        }

        @Singleton
        @Provides
        fun provideWeatherApiService(retrofit: Retrofit): WeatherApiService =
                retrofit.create(WeatherApiService::class.java)
}
```
  
  
# 🟩 Retrofit2の自動生成用のInterfaceを作成
```kotlin
interface NewsApiService {

    @GET("/v2/top-headlines")
    suspend fun getTopHeadlines(): Response<ApiResponse>
}

```
  
## 🟡
  
  
.
# 🟩 戻り値型の「Call」「Response」の違い
どちらも非同期処理としたい時に、使用する戻り値の型。

* Call:　    Retrofit 2.6 ”より前”
* Response:  Retrofit 2.6 ”以降”  
  
  
※非同期にする必要がないなら、戻り値の型は、Response<T> とはせず、**ただの T** 。 
  
```kotlin
```
  
## 🟡
  
   
    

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
# 🟩  

  
  
## 🟡

 
```kotlin
```
  
    
  
.
  