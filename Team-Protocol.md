# Header
```Text
Content-Type : application/json
Authorization : Bearer ~
Accept-Language : ko-KR,ko;q=0.9, en-US;q=0.8, en;q=0.7
```
* `Authorization` : 인증정보
* `Accept-Language` : 언어/지역 정보

# Timezone
* 서버는 모든 시간을 UTC 로 처리한다.
* 서버는 클라이언트에게 시간정보 형식을 UTC ISO String (2024-04-08T09:41:16.733+00:00) 으로 전달한다.
* 클라이언트는 디바이스의 타임존에 맞게 서버에서 받은 시간정보를 변경한다.

# Validation check
* 유효성 및 데이터 정합성 체크시 CustomAssert.class 를 활용한다.
```Java
CustomAssert.notNull(userDto.getEmail(), MsgConsts.ERROR_NOT_BLANK, "[email]");
CustomAssert.notNull(userDto.getFirstName(), MsgConsts.ERROR_NOT_BLANK, "[firstName]");
CustomAssert.notNull(userDto.getLastName(), MsgConsts.ERROR_NOT_BLANK, "[lastName]");
CustomAssert.notNull(userDto.getTelNo(), MsgConsts.ERROR_NOT_BLANK, "[email]");
```