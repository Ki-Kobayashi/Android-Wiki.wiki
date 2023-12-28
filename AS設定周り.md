## 🟩　ビルドログの文字化け
*「メニュー＞Help＞Edit Custom VM Options..」を選択する。
* 以下の🌟箇所を追加
```
# custom Android Studio VM options, see https://developer.android.com/studio/intro/studio-config.html
-Dfile.encoding=UTF-8 🌟
```
* ASの**再起動**する
  
.
  
    
## 🟩自動インポートの設定
https://codeforfun.jp/android-studio-how-to-enable-auto-import/
### 🟡Step１
Android Studio のメニューバーから 下記選択 
*  Windows の場合は「File → Settings」
*  Mac の場合は「Android Studio → Preferences」


### 🟡Step２
左側のメニューから Editor → General → Auto Import を開きます。  

### 🟡Step３
Java か Kotlin の使用している言語、または両方の以下2つの項目にチェック  
* Add unambiguous imports on the fly
* Optimize imports on the fly
