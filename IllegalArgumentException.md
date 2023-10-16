# Checked Exception과 Unchecked Exception
![image](https://github.com/MTVSquad/service-operation/assets/94158097/6535a4c0-c732-4b43-84b0-3ad23e2d4336)

ㅇㅇ

```
    private void validateNickname(String nickname) {

        String isRegExp = "^[가-힣a-zA-Z]{2,8}$";

        Pattern pattern = Pattern.compile(isRegExp);

        Matcher matcher = pattern.matcher(nickname);

        if(!matcher.matches()) {
            throw new IllegalArgumentException("닉네임 생성 규칙과 일치하지 않습니다.");
        }
    }
```


IllegalArgumentException은 uncheck Exception이라서 Runtime Error가 발생하지 않음(compile exception x, runtime exception)

## 참고
https://devlog-wjdrbs96.tistory.com/351