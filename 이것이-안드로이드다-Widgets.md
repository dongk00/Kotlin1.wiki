~~~
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">
~~~
1. Text

![image](https://user-images.githubusercontent.com/77681440/137620585-42cc6dd5-94cd-4dde-af56-5e628f8a27d6.png)

text 

>* string.xml에 미리 정의해놓고 가져다 사용하는 것이 다국어 처리, 텍스트 수정 등 앱 관리에 용이

textColor

>* 16진수 -> 투명도 + Red + Green + Blue   
>  00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f   
>  10 11 12 13 14                             ....   
> ....                                 fc fd fe ff   
>* 투명값 생략 가능
>* color.xml에 색상 미리 정의 가능

~~~
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="red">#FFFF0000</color>
</resources>
~~~

textSize

>* 단위 : dp, px, sp -> 텍스트는 sp(scale_independent pixels) 주로 사용, 일반적으로는 dp 사용
>* value 파일에 Values Resource File에 dimens.xml 추가 후 사용 가능

textStyle

> normal, bold, italic

max, min Lines

>*max : 설정한 줄 이상으로 출력되지 않는다.

>*min : 입력 가능한 최소 줄 수가 미리 그려진다.

ellipsize

>* 문자열이 길어서 글자가 잘릴 때 -> 말줄임(...) 표시 or 글자가 좌우로 흐르는 효과(marquee)
>* none, start, middle, end, marquee ( -> singleLine = true, focusable

~~~
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <dimen name="text_size">24sp</dimen>
</resources>
~~~
