# 🟩 公式
https://developer.android.com/kotlin/flow?hl=ja  
```kotlin
```
  
  
## 🟡 
 
```kotlin
```
  
    
  
.
# 🟩 Producer（生産側） より Consumer（消費/受け取り側）が遅い時の問題
◆問題の条件
* はやい：Producer（生産側）
* おそい：Consumer（消費/受け取り側）  
  
　   
## 🟡 何が問題か
上記の場合、下記の問題が発生する
* 「ブロッキングエラー」
* 「メモリーエラー」
 
```kotlin
```
  
    
  
.
# 🟩 combine 関数   

combine は、KotlinのFlow APIの一部であり、複数の非同期データソース（Flow）を組み合わせて新しい Flow を生成するための関数。  
具体的には、combine は複数の Flow を監視し、どれか一つの Flow が新しい値を放出すると、指定したロジック（ラムダ式）が実行され、その結果として新しい Flow が生成される  
.  
🟡基本系  
```kotlin
combine(
    flow1,  // 最初のFlow
    flow2,  // 2番目のFlow
    // ...
) { value1, value2, ... ->
    // value1, value2, ... は各Flowの最新の値を表す
    // これらの値を組み合わせて新しい値を生成するロジックを記述
}
```
  
  
.  
🟡実例  
https://github.com/android/nowinandroid/blob/main/core/domain/src/main/kotlin/com/google/samples/apps/nowinandroid/core/domain/GetFollowableTopicsUseCase.kt  
```kotlin
// "invoke" オペレーターをオーバーロードした関数
operator fun invoke(sortBy: TopicSortField = NONE): Flow<List<FollowableTopic>> = combine(
    // 2つの非同期データソース（ユーザーデータとトピックのリスト）を組み合わせる
    userDataRepository.userData,
    topicsRepository.getTopics(),
) { userData, topics ->
    // トピックをフォローできる形式に変換する
    val followedTopics = topics
        .map { topic ->
            FollowableTopic(
                topic = topic,
                // トピックがユーザーによってフォローされているかどうかを示す
                isFollowed = topic.id in userData.followedTopics,
            )
        }

    // ソートの基準に応じてトピックをソートする
    when (sortBy) {
        // 名前順でソートする場合
        NAME -> followedTopics.sortedBy { it.topic.name }
        // それ以外の場合は元の順序のまま
        else -> followedTopics
    }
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