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
```kotlin
val numbers = listOf(1, 2, 3, 4, 5)

try {
    // インデックスが範囲外のため、例外が発生する
    println(numbers[10])
} catch (e: IndexOutOfBoundsException) {
    // 例外がキャッチされる
    println("エラーが発生しました：${e.message}")
}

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










































































































































































