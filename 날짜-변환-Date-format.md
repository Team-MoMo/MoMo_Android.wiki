# 날짜 변환 Date format

* 서버에서 보내주는 UTC 포맷의 String을 Date로 변환

![image](https://user-images.githubusercontent.com/38918396/104727578-e6837900-5778-11eb-8ddb-20def99e5809.png)

```kotlin
// string to date
val strDate = "2020-08-16T00:00:00.000Z"
val dateformat = SimpleDateFormat("yyyy-MM-dd'T'HH:mm:sss.sss'Z'", Locale.KOREA).parse(strDate)
```
   => String으로 받아온 형식과 SimpleDateFormat의 형식이 같아야 제대로 변환됨

<br>

* Date를 원하는 형식으로 변환해서 사용

    ![image](https://user-images.githubusercontent.com/38918396/104727885-70334680-5779-11eb-92c2-71886a50790e.png)

    * 해당 뷰의 경우 yyyy. MM. dd. EEEE 의 형식을 갖고 있다. (EE는 월, EEEE는 월요일)
    * SimpleDateFormat("원하는 출력 포맷", "원하는 출력 언어").format(dateformat)

```kotlin
// string to date
val strDate = "2020-08-16T00:00:00.000Z"
val dateformat = SimpleDateFormat("yyyy-MM-dd'T'HH:mm:sss.sss'Z'", Locale.KOREA).parse(strDate)

// 원하는 포맷대로 출력
val diary_day = SimpleDateFormat("yyyy. MM. dd. EEEE", Locale.KOREA).format(dateformat)
```