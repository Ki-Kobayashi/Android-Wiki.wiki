🌟参考  
https://qiita.com/gottie/items/a60aed29a40155061e88
https://qiita.com/gottie/items/a60aed29a40155061e88
  
  
# 🟩 【.idea系】管理した方がいいファイル（チーム開発の場合）  
## 🟡.idea/misc.xml
* プロジェクトで使用するJavaSDKのバージョン情報を定義するファイル
* プロジェクトを複数人で開発する場合には開発者で足並みを揃えた方がいい
* ProjectRootManagerでJavaSDKのバージョン情報が定義されてる  
🚨ユーザ固有のファイルパスで生成される場合ある。その場合は適宜 $PROJECT_DIR$ に置き換える。
  
## 🟡.idea/compiler.xml
* [コンパイル](https://d.hatena.ne.jp/keyword/%A5%B3%A5%F3%A5%D1%A5%A4%A5%EB)時の[Java](https://d.hatena.ne.jp/keyword/Java)のバージョン情報を定義するファイル
* [アノテーション](https://d.hatena.ne.jp/keyword/%A5%A2%A5%CE%A5%C6%A1%BC%A5%B7%A5%E7%A5%F3)プロセッサのON/OFFの設定もある
* bytecodeTargetLevel target="1.8"の部分は⁠⁠Preferencesの Gradle⁠で設定した内容になる  
  
## 🟡.idea/gradle.xml
* Gradle設定を定義する[XML](https://d.hatena.ne.jp/keyword/XML)ファイル
* Gradleのオプション設定（⁠⁠Preferencesの Gradle⁠の設定）は、主に.idea/gradle.[xml](https://d.hatena.ne.jp/keyword/xml)に保存される
* gradleJvmというオプションでGradle [JDK](https://d.hatena.ne.jp/keyword/JDK)の情報を定義しているから、管理推奨
  
## 🟡
## 🟡
## 🟡

```kotlin
```
  
  
## 🟡 
 
```kotlin
```
  
    
  
.
# 🟩 gitignoreを簡単に作成できるのもあるが・・・
https://www.toptal.com/developers/gitignore
完璧ではなさそう・・・？  
```kotlin
```
  
  
  
## 🟡 
 
```kotlin
```
  
    
  
.
# 🟩設定(GUI)をプロジェクトの設定ファイルに反映させる。　　
「Settings」->「Editor」->「Code Style」  
SchemeをDefaultからProjectに変更する。      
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