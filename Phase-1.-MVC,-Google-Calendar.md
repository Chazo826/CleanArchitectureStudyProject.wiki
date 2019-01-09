# 목표
MVC 패턴으로 Google Calendar Api를 연동하고 일정들을 TextView로 뿌린다.
1. Google Id로 로그인이 가능해야한다
2. 로그인한 Id의 캘린더 리스트를 가져온다
3. 선택한 캘린더의 일정들을 가져온다.
4. TextView에 전부 뿌려준다.

# 구조
Model - Google Calendar Api  
View, Controller - Auth, Calendar List, Calendar

# 사용 라이브러리
* Dagger2
* AAC navagation
* Jetpack
* RxJava

# Google Auth
```kotlin
val credential = GoogleAccountCredential
                .usingOAuth2(context, Arrays.asList(CalendarScopes.CALENDAR))
                .setBackOff(ExponentialBackOff())
```
Google Calendar Api의 라이브러리를 사용하려면 AccountCredential이 필요하다.

```kotlin
credential.selectedAccoutName = name
```
그 후 Name을 설정해주어야 한다. 설정된 Name이 없다면 
```kotlin
startActivityForResult(credential.newChooseAccountIntent(), RC_ACCOUNT_PICKER)
```
위 코드를 통해 google 계정을 받아올 수 있다.