~~~
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">
~~~
1. Text
![image](https://github.com/dongk00/Kotlin1/issues/1#issue-1028265969)

text 

>* string.xml에 미리 정의해놓고 가져다 사용하는 것이 다국어 처리, 텍스트 수정 등 앱 관리에 용이

textColor

>* 16진수 -> 투명도 + Red + Green + Blue   
>  00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f   
>  10 11 12 13 14                             ....   
> ....                                 fc fd fe ff   
>* 투명값 생략 가능
>* color.xml에 색상 미리 정의 가능

textSize

>* 단위 : dp, px, sp -> 텍스트는 sp(scale_independent pixels) 주로 사용
>* value 파일에 Values Resource File에 dimens.xml 추가 후 사용 가능

~~~
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <dimen name="text_size">24sp</dimen>
</resources>
~~~
