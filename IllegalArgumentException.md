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


IllegalArgumentException은 uncheck Exception이라서 Runtime Error가 발생하지 않음