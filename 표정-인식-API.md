# 표정 인식 API

`BASE URL : 여러분들이 생성한 EC2의 퍼블릭 DNS or IPv4 퍼블릭 IP:3000`

<br/>

|메소드|내용|설명|
|------|---|---|
|POST|/api/rekognition|인물 사진을 업로드하면 표정을 인식하여 가장 높은 표정 값을 반환합니다.|

### 요청 바디

```javascript
{
    "Image": {
        "Bytes" : 이미지 파일
    }
}
```

### 응답 바디

**표정 인식 성공**
```javascript
{
    "emotion" : "HAPPY"
}
```

**표정인식 실패**
```javascript
{
    "emotion" : "none"
}
```

