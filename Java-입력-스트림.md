InputStream, InputStreamReader, BufferedReader 모두 자바에서 입력 스트림을 다루는 클래스이다. 하지만 각각 다른 목적을 가지고 있다.

## 스트림(Stream)이란,
- 자바에서 한쪽에서 다른 쪽으로 데이터를 전달하려면, 두 대상을 연결하고 데이터를 전송할 수 있는 무언가가 필요한데 이것을 스트림이라고 한다.
- "데이터를 운반하는데 사용되는 연결 통로"이다.
- 스트림은 단방향통신만 가능하기 때문에 하나의 스트림으로 입력과 출력을 동시에 처리할 수 없다. 따라서 입력과 출력을 동시에 수행하려면 입력스트림(input stream), 출력스트림(output stream) 2개가 모두 필요하다.

## InputStream
- 바이트 스트림을 처리하기 위한 최상의 클래스이며, 바이트 단위로 데이터를 읽어드린다.
- `InputStream`에는 입력 대상에 따라 다양한 자손 클래스가 있다.

|입력스트림|입출력 대상의 종류|
|---|---|
|**File**InputStream|파일|
|**ByteArray**InputStream|메모리(byte배열)|
|**pipedInput**Stream|프로세스(프로세스간의 통신)|
|**Audio**InputStream|오디오 장치|

## 보조 스트림
- 스트림의 기능을 보완하기 위한 보조스트림이 존재한다.
- 실제 데이터를 주고받는 스트림이 아니기 때문에 데이터를 입출력할 수 있진 않지만, 스트림의 기능을 향상시키거나 새로운 기능을 추가할 수 있다.
- 보조스트림만으로는 입출력을 처리할 수 없고, 스트림을 먼저 생성한 다음에 이를 이용해서 보조스트림을 생성해야 한다.

|입력보조스트림|설명|
|---|---|
|**Filter**InputStream|필터를 이용한 입출력 처리|
|**Buffered**InputStream|버퍼를 이용한 입출력 성능 향상|
|**Data**InputStream|int,float와 같은 기본형 단위로 데이터를 처리하는 기능|
|**Sequence**InputStream|두 개의 스트림을 하나로 연결|

## InputStreamReader
- 바이트기반의 스트림인 `InputStream`을 문자열 스트림으로 변환하는 클래스이다.
- 또한 바이트기반 스트림의 데이터를 지정된 인코딩의 문자데이터로 변환하는 작업을 수행한다.
``` java
InputStreamReader ir = new InputStreamReader(new InputStream(), "UTF-8");
```
- InputStream으로부터 읽어들인 바이트 데이터를 문자열 데이터로 변환한다.
- 외부로부터 입력되는 데이터는 일반적으로 바이트(byte) 단위로 전송된다. 따라서 일단 `InputStream`을 이용해 바이트 데이터를 읽어들인다. 하지만 Java는 내부적으로 문자열을 유니코드(Unicode)로 처리하기 때문에 프로그램에서 문자열을 다루기 위하여 `InputStreamReader`를 이용해서 문자열로 변환하는 것이다.
- `InputStream`으로 읽어들인 바이트 데이터를 문자열 데이터로 변환하는데, 데이터가 어떤 인코딩 방식으로 되어 있는지 알고 인코딩 방식을 지정해줘야 한다.


## BufferedReader 보조 스트림
- 버퍼를 이용해서 입력의 효율을 높일 수 있도록 해주는 역할을 한다. 버퍼를 이용하면 입출력의 효율이 비교할 수 없을 정도로 좋아진다.
- `BufferedReader`의 `readLine()` 메소드를 사용하면 데이터를 한 줄씩 읽을 수 있어 텍스트 파일을 한 줄씩 읽어들이는 경우에 유용하다.
``` java
BufferedReader br = new InputStreamReader(new InputStream(), "UTF-8");
```