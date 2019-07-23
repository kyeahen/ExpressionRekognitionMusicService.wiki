# 음악 추천 API

`BASE URL : 여러분들이 생성한 EC2의 퍼블릭 DNS or IPv4 퍼블릭 IP:3000`

<br/>

|메소드|내용|설명|
|------|---|---|
|GET|/api/music/{emotion}|기분에 알맞는 음악 추천 리스트를 반환합니다.|

### 요청 바디

```javascript
{
    "emotion" : "HAPPY"
}
```

### 응답 바디

```javascript
[
  {
    "id": 1,
    "singer": "EXO",
    "title": "LOVESHOT",
    "emotion": "HAPPY, SURPRISED, SAD",
    "image": "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRGB_L2sWU53M9j-XSDkZzIM8dT72hTPY2km1X4bX2STlCGj_Hh",
    "url": "RgWGNi6O7TM"
  }
]
```

