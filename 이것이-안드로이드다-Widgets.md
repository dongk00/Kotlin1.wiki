~~~
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">
~~~
# Text

![image](https://user-images.githubusercontent.com/77681440/137620585-42cc6dd5-94cd-4dde-af56-5e628f8a27d6.png)

## TextView 속성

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

~~~
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <dimen name="text_size">24sp</dimen>
</resources>
~~~


textStyle

> normal, bold, italic

max, min Lines

>*max : 설정한 줄 이상으로 출력되지 않는다.

>*min : 입력 가능한 최소 줄 수가 미리 그려진다.

ellipsize

>* 문자열이 길어서 글자가 잘릴 때 -> 말줄임(...) 표시 or 글자가 좌우로 흐르는 효과(marquee)
>* none, start, middle, end, marquee 
(marquee -> (xml) singleLine = true, marqueeRepeatLimit, (kt) text.isSelected = true)

fontFamily

>*글꼴 설정
-> res 우클릭 > new > android resource directory > 다운받은 글꼴 추가 > @font/글꼴 속성 추가

ems

> 현재 글꼴의 크기를 기준으로 너비를 설정, 1 > 1배, 2 > 2배

lines

> 텍스트 뷰의 높이를 설정한 줄 수로 고정

maxLength

>텍스트의 전체 길이 제한


## EditText 속성 ( Ab 아이콘 붙어있는 text)

EditText 실시간으로 처리

~~~
binding.editText.addTextChangedListener {
    if (it.toString().length >= 8 ) //8자 이상일 때 출력
    Log.d("EditText", "$it")
}
~~~

hint

>클릭하면 사라지는 미리보기 작성

inputType

> * 키보드의 타입 변경
> * Uri, EmailAddress, Password, VisiblePassword, number, numberPassword, phone, date 등

imeOption

> * 입력 완료 후 이벤트 처리

![image](https://user-images.githubusercontent.com/77681440/137658107-5681a89e-e4d9-4404-b00b-c8db7c55ef14.png)

## ImageButton

* 이미지뷰의 속성을 거의 그대로 사용

* drawable 파일 안에 이미지 파일 다운 > src = "@drawable/파일"

background

> 기본 회색 배경으로 설정

scaleType

>matrix, fixXY, fitStart, fitCenter, fitEnd, center, centerCrop, centerInside

tint

>이미지 영역에 색을 채우는 속성

alpha

> 투명도 조절 0 ~ 1, 1 > 불투명, 0 > 투명

## RadioButton

> * RadioGroup 과 보통 같이 사용 (하나의 단위)
> * 여러 선택지 중 하나만 선택할 수 있다.

orientation

> 가로, 세로 정렬 결정

checkedButton

>미리 선택되어 있는 라디오버튼 설정

~~~
<RadioGroup
    android:id="@+id/radioGroup"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:checkedButton="@id/radio1">
    <RadioButton
        android:id="@+id/radio1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
    <RadioButton
        android:id="@+id/radio2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
    <RadioButton
        android:id="@+id/radio3"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
</RadioGroup>
~~~
~~~
binding.radioGroup.setOnCheckedChangeListener { group, checkedId ->
    when(checkedId){
        R.id.radio1 -> Log.d("RadioButton", "Radio1")
        R.id.radio2 -> Log.d("RadioButton", "Radio2")
        R.id.radio3 -> Log.d("RadioButton", "Radio3")
    }
}
~~~

## CheckBox

> * 여러 선택지를 선택할 수 있다.

모든 체크박스에 각각 리스너 달아주기
~~~
binding.checkbox1.setOnCheckedChangeListener { buttonView, isChecked ->
    if(isChecked) Log.d("CheckBox", "check1")
}
binding.checkbox2.setOnCheckedChangeListener { buttonView, isChecked ->
    if(isChecked) Log.d("CheckBox", "check2")
}
binding.checkbox3.setOnCheckedChangeListener { buttonView, isChecked ->
    if(isChecked) Log.d("CheckBox", "check3")
}
~~~

리스너를 미리 만들고 적용
~~~
val checkListener by lazy {CompoundButton.OnCheckedChangeListener{buttonView: CompoundButton?, isChecked: Boolean ->
    when(buttonView?.id){
        R.id.checkbox1 -> Log.d("CheckBox", "check1")
        R.id.checkbox2 -> Log.d("CheckBox", "check2")
        R.id.checkbox3 -> Log.d("CheckBox", "check3")
    }
}}
~~~

~~~
binding.checkbox1.setOnCheckedChangeListener(checkListener)
binding.checkbox2.setOnCheckedChangeListener(checkListener)
binding.checkbox3.setOnCheckedChangeListener(checkListener)
~~~

## Toggle

> 체크박스와 동일, 디자인만 다름 

## Switch

> CompoundButton을 상속받아 사용

## ImageView

> 이미지버튼과 유사

> 이미지를 보여주는 용도로만 사용하는 것이 좋다.

## ProgressBar

>진행 상태를 나타낸다.

## SeekBar

> 볼륨 조절, 재생 시간 조절 등

max

> 시크바의 최댓값 설정, 기본 100

progress

> 시크바의 처음 시작값을 설정, 기본 0

onProgressChanged

> seekBar (Seekbar): 시크바
> progress (Int) : 시크바의 progress 값
> fromUser (Boolean) : 사용자 터치 여부, 사용자에 의한 변경 > true

onStart(Stop)TrackingTouch

>유저가 touch 시작, 끝냈을 때 작동

~~~
binding.seekBar.setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener{
    override fun onProgressChanged(seekBar: SeekBar?, progress: Int, fromUser: Boolean) {
        binding.text.text = "$progress"
    }

    override fun onStartTrackingTouch(seekBar: SeekBar?) {
    }

    override fun onStopTrackingTouch(seekBar: SeekBar?) {
    }

})
~~~

## RatingBar

> 별점을 매긴다.

numStars

> 전체 표시되는 별의 개수 설정

rating

> 처음 시작값을 설정

stepSize

> 별을 드래그했을 때 움직이는 최소 단위
> 0.1로 설정하면 별 하나를 10단위로 쪼갠다.

~~~
binding.ratingBar.setOnRatingBarChangeListener { ratingBar, rating, fromUser ->
} // SeekBar와 거의 비슷하다.
~~~

*** SeekBar Interface vs RatingBar Interface

~~~
public interface OnSeekBarChangeListener {
    void onSeekBarChanged(SeekBar seekBar, int progress, boolean fromUser);
    void onStartTrackingTouch(SeekBar seekBar);
    void onStopTrackingTouch(SeekBar seekBar);

public interface OnRatingBarChangeListener {
    void onRatingChanged(RatingBar ratingbar, float rating, boolean fromUser);
}
~~~
Seek bar

> 메서드가 2개 이상이여서 메서드를 모두 구현해야 함

Rating bar

> 메서드가 1개면 메서드의 이름을 작성하지 않고 중괄호(람다식)로 축약 가능