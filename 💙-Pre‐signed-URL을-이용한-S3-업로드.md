# 파일 업로드 구현 플로우

<aside>
🚧 **(코드는 흐름만 읽고 사용하지마세요…. GPT가 써준거임)**

</aside>

**Pre-signed URL 사용**: AWS S3의 Pre-signed URL을 사용하면, 클라이언트가 서버로부터 임시 권한을 부여받아 파일을 업로드할 수 있습니다. 이 방식은 클라이언트에게 S3 버킷에 대한 직접적인 접근 권한을 부여하지 않으면서도, 파일 업로드를 안전하게 처리할 수 있게 해줍니다. 서버는 업로드할 파일의 조건을 지정하여 Pre-signed URL을 생성하고, 이 URL을 클라이언트에게 전달합니다. 클라이언트는 이 URL을 사용하여 파일을 업로드하고, 업로드 성공 후 서버에 결과를 알립니다.

### 1. 프론트엔드 (Next.js): 업로드할 이미지 정보를 백엔드로 전송하여 Pre-signed URL 요청

```jsx
// 이미지 업로드를 위한 Pre-signed URL 요청
async function requestPresignedUrl(file) {
  const response = await fetch('/api/request-presigned-url', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      fileName: file.name,
      fileType: file.type,
    }),
  });
  const data = await response.json();
  return data.presignedUrl;
}
```

### **2. 백엔드(Spring boot) : 백엔드에서 Pre-signed URL 생성 및 응답**

### **3.** 프론트엔드 (Next.js):  **Pre-signed URL을 사용하여 S3에 이미지 업로드**

```jsx
async function uploadImageToS3(file) {
  const presignedUrl = await requestPresignedUrl(file);

  // Pre-signed URL을 사용하여 S3에 파일 업로드
  const response = await fetch(presignedUrl, {
    method: 'PUT',
    headers: {
      'Content-Type': file.type,
    },
    body: file,
  });

  if (response.ok) {
    console.log('Upload successful');
  } else {
    console.error('Upload failed');
  }
}

```

### **4.** 프론트엔드 (Next.js): **업로드 성공 후, 필요한 경우 백엔드에 업로드 완료 알림 및 추가 처리 요청**

```jsx
// 업로드 성공 후 백엔드에 알림
async function notifyUploadSuccess(file) {
  const response = await fetch('/api/upload-success', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      fileName: file.name,
      // 추가 정보
    }),
  });
  // 처리 결과 확인
}

```