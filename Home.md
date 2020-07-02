# FlipFlop Media SDK for Android

## 요구사항
 - API 레벨 19 이상

## 설치

 - 최상위 build.gradle에 다음 항목을 추가한다.
```
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
        maven { url 'https://dl.bintray.com/jocoos/flipflop/' }
    }
}
```
 - 프로젝트의 build.gradle에 다음 항목을 추가한다.
```
implementation('com.jocoos.flipflop:flipflop-media-sdk:0.7.22@aar') {
    transitive = true
}
```

## 권한 설정
 - FlipFlop Media SDK를 사용하여 앱 개발시 아래의 권한을 넣어주어야 한다.
```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.CAMERA" />
```
## Conference 사용법

 - 시작하기시나리오: 초기화->서버접속->방생성->방참여->방삭제->리셋
 - 참여하기시나리오: 초기화->서버접속->방참여->리셋

### Conference 초기화
 - Parameter
 - - preview: FFView 자신의 영상 프리뷰를 볼 수 있는 뷰
 - - config: FFConferenceConfig 비디오 퀄러티 설정

```
val config = FFConferenceConfig()
val conference = FlipFlopMedia.getConference()
conference.listener = this
conference.prepare(preview, config)
```


```
interface FFConferenceListener {

    fun onPrepared(conference: FFConference)

    fun onConnected(conference: FFConference)

    fun onDisconnected(conference: FFConference)

    fun onRoomCreated(conference: FFConference, roomID: Long)

    fun onRoomDeleted(conference: FFConference, roomID: Long)

    fun onJoined(conference: FFConference, roomID: Long, userID: Long): FFView?

    fun onLeaved(conference: FFConference, roomID: Long, userID: Long)

    fun onError(conference: FFConference, errorCode: Int, error: String)
}
```

### 서버에 접속
 - 비디오 서버에 연결하기
```
conference.connect()
```

### 서버에 접속끊기
 - 비디오 서버 연결 끊기
```
conference.disconnect()
```

### 방 생성하기
 - Parameter
 - - maxPublisher: 방에서 영상 음성을 전송할 수 있는 최대인원
```
val maxPublisher = 4
conference.createRoom(maxPublisher)
```

### 방 삭제하기
 - Parameter
 - - roomID: Long 방 ID
```
val roomID: Long = 0
conference.destroyRoom(roomID)
```

### 방 참여하기
 - Parameter
 - - roomID: Long 방 ID
 - - userID: Long 접속할 ID(유니크 해야 함)
```
val roomID: Long = 0
conference.join(roomID, userID)
```

### 방 나가기
 - Parameter
 - - roomID: Long 방 ID
```
conference.leave(roomID)
```

### 리소스 해제하기
```
conference.reset()
```

### 카메라 전환하기
```
conference.switchCamera()
```

## RTC 사용법

 - 방송하기시나리오: 초기화->서버접속->방생성->방참여->방삭제->리셋
 - 방송보기시나리오: 초기화->서버접속->방참여->리셋

### 초기화
 - Parameter
 - - preview: FFView 자신의 영상 프리뷰를 볼 수 있는 뷰
 - - config: FFRTCConfig 비디오 퀄러티 설정

```
val config = FFRTCConfig()
val conference = FlipFlopMedia.getRTC()
conference.listener = this
conference.prepare(preview, config)
```

```
interface FFRTCListener {
    fun onPrepared(rtc: FFRTC)

    fun onConnected(rtc: FFRTC)

    fun onDisconnected(rtc: FFRTC)

    fun onRoomCreated(rtc: FFRTC, roomID: Long)

    fun onRoomDeleted(rtc: FFRTC, roomID: Long)

    fun onError(rtc: FFRTC, errorCode: Int, error: String)
}
```

### 서버에 접속
 - 비디오 서버에 연결하기
```
rtc.connect()
```

### 서버에 접속 끊기
 - 비디오 서버 연결 끊기
```
rtc.disconnect()
```

### 방 생성하기
```
rtc.createRoom()
```

### 방 삭제하기
 - Parameter
 - - roomID: Long 방 ID
```
rtc.destroyRoom(roomID)
```

### 방 참여하기
 - Parameter
 - - roomID: Long 방 ID
 - - userID: Long 접속할 아이디(유니크 해야 함)
```
val roomID: Long = 1234
val userID: Long = 5678
rtc.join(roomID, userId)
```
### 방 나가기
 - Parameter
 - - roomID: Long 방 ID
```
val roomID: Long = 1234
rtc.leave(roomID)
```

### 리소스 해제하기
```
rtc.reset()
```

### 카메라 전환하기
```
rtc.switchCamera()
```