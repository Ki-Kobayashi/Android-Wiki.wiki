# 🟩 StateFlowとLiveDataの違い

|                              | StateFlow<br>（状態保持に特化したSharedFlow）                                                               | LiveData                                                                                                    | 
| ---------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | 
| 初期値                       | ・初期値必須（非Null）<br>・初期値が必ず通知される                                                          | ・初期値不要（Null許容）<br>・Observeのタイミングでは何も通知されない<br>・Javaベース                       | 
| メイン・ワーカースレッド代入 | xxx.value = 〇〇<br><br>※一律な書き方                                                                      | ・ワーカースレッド<br>　　xxx.postValue(〇〇)<br>・メインスレッド<br>　　xxx.value = 〇〇                   | 
| FragmentでのCollect          | ・lifecycleScope.launch(スレッド指定){}  <br>　　or<br>・launchIn<br><br>を使用できるためスレッド制御が柔軟 | できない・・・                                                                                              | 
| 通知生存期間                 | CoroutineScopeが生きている間なら、バックグラウンドにAPPがいても通知される                                   | 下記2つを満たしていないと、通知されない<br>・ライフサイクルがSTATED<br>　　　　　＋<br>・フォアグランド<br> | 
 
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