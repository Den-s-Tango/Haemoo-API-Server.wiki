# Presigned URL

## Presigned URL이란?

* **특정 파일이나 객체에 대해, 권한이 없는 사용자도 접근하여 이용할 수 있도록 ==미리 서명된 URL==을 생성해서 제공하는 기술**이다.
* URL 서명에는 보통 **누가, 어떤 리소스, 어떤 동작, 만료 기간** 등의 정보와 **비밀키 기반의 signature**이 담겨있다.
* 보통 **클라우드 스토리지 서비스에서 파일을 업로드/다운로드할 때** 많이 사용된다.

## 탄생 배경

* 2006년 Amazon에서 객체 스토리지 서비스인 S3가 출시되었을 때, 특정 이용자가 원하는 객체에 접근하기 위해선 버킷 정책이나 ACL을 관리해야 했었다.
* 이는 매번 정책을 바꾸거나 자격 증명을 관리해야하는 **번거로움**이 있었고, 사용자에게 직접 키를 주는 건 유출 위험이 있는 등 **보안에 큰 문제**였다.
* 또한 과거 대부분의 서비스에선 사용자가 용량이 큰 데이터를 업로드할 때 서버를 거쳐야 했고 이는 **서버에 큰 부하를 주는 문제**가 있었다.
* 이러한 성능, 보안 문제를 해결하기 위해 **클라이언트가 직접 클라우드에 대용량 데이터를 업로드하게 하고 이를 안전하고 쉽게 해결하기 위해 presigned URL이 탄생**하였다.

## 동작 과정

<img width="684" height="369" alt="image" src="https://github.com/user-attachments/assets/a255639f-e3e3-4115-953b-4a10cce19fe8" />

- - -
# Presigned URL을 이용하는 다양한 File Upload 방법

* AWS에서는 presigned URL을 이용한 파일 업로드를 위해 두 개의 표준 API를 제공한다.

## 단일 PUT 방법

* 클라이언트가 **presigned URL을 하나 발급** 받아 PUT 메서드로 **파일 전체를 한번에 업로드**하는 방식이다.
* 구현이 간단하고 용량이 적은 파일에 적합하다. 
	* AWS 기준으로 **최대 5GB**의 단일 객체를 업로드할 수 있다.
* 대용량 파일 업로드시, 타임아웃이나 네트워크 끊김에 취약하다.

## Multipart Upload

<img width="699" height="363" alt="image" src="https://github.com/user-attachments/assets/350068de-0ff0-42d3-90f8-3138f45a8cd2" />

* 업로드할 파일을 작은 part로 나누어서 각 부분을 개별적으로 업로드한다. 
* S3는 현재까지 몇 개의 part가 업로드되었는지 사용자에게 진행 사항을 제공할 수 있다.
* 모든 part가 업로드되면 AWS에서 하나의 객체로 조립하여 저장한다.
	* AWS에선 100MB 이상의 객체는 multipart upload를 권장한다.
* 총 4단계의 프로세스로 구성되어 있다.
	1. Multipart 업로드 시작
		* 클라이언트가 서버에게 `initiate-upload`를 요청하면 서버가 고유 식별자인 `Upload ID`를 반환한다. 클라이언트는 부분 업로드, 업로드 완료 또는 중단 요청 시 항상 `Upload ID`를 포함해야한다.
	2. Presigned URL 발급
		* 클라이언트는 `Upload ID`와 함께 `partCount`나 `partSize`를 서버에게 보내 presigned URL 발급 요청을 하고 서버는 이를 기반으로 `partNumber`들을 생성해서 각각에 대해 AWS에 presigned URL들을 요청한다.
		* `PartNumber`는 1부터 10,000까지이며, AWS는 파트 번호를 통해 업로드하는 객체의 각 부분과 그 위치를 고유하게 식별한다. 
		* 파트 번호가 꼭 연속적일 필요는 없다(1, 4, 15, ...). 하지만 만약 이전과 동일한 파트 번호를 받으면 해당 부분에 덮어써서 저장한다.
		* 서버는 presigned URL을 발급 받으면 클라이언트에게 `Upload ID`와 함께 presigned URL 배열을 응답한다.
	3. Presigned URL part 업로드
		* 클라이언트는 발급받은 각각의 presigned URL에 `PUT` 메서드로 바이너리를 실어서 업로드한다.
		* 하나의 part는 5MB ~ 5GB까지의 내용을 실을 수 있다. 마지막 part는 5MB여도 괜찮다.
		* 5MB 이하의 part 하나만을 업로드할 수도 있다. part는 최대 5GB까지 10,000개까지 업로드 가능하로 이론상 5TB 크기의 파일까지 업로드 가능하다.
		* 파일을 업로드하면 S3는 응답 헤더에 `Etag`(Entity Tag)를 포함하며, 클라이언트는 각 part마다 `partNumber`와 응답 받은 `Etag`를 매칭하여 보관해야 한다.
	4. Multipart 업로드 완료
		* 멀티 파트 업로드가 완료되면 클라이언트는 `Upload ID`와 각 `PartNumber`와 매칭되는 `Etag` 값을 배열로 포함하여 전송한다.
		* S3는 `PartNumber`와 `Etag`를 기반으로 객체를 재조립한다.
		* 업로드 완료를 하지 않으면 S3 버킷에 파일이 생성되지 않는다.
* 만약 예기치 못한 이슈가 발생했다면 멀티파트 업로드를 취소하거나 완료해야 업로드된 파트의 스토리지 비용이 청구되지 않는다. 따라서 예외가 발생하면 멀티파트 업로드를 취소해야 한다. 이후 다시 업로드를 할 때는 새로운 `Upload ID`를 발급 받아야 한다.
* 아래 그림에서 1, 2, 5, 6번 과정만이 서버를 거치며 나머지는 클라이언트와 S3 간의 직접적으로 이루어지는 통신이다.
	<img width="1406" height="2500" alt="image" src="https://github.com/user-attachments/assets/deafbe9d-5762-44ee-ac3e-2fc83a872bf1" />

- - -
# 참고 자료

* [Spring Boot에서 S3에 파일을 업로드하는 세 가지 방법](https://techblog.woowahan.com/11392/)
* [Nest.js : AWS S3 Presigned url 사용하기 - 1](https://suloth.tistory.com/188)
* [[AWS] Uploading objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html)