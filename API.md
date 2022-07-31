# 이미지

## GET /api/image/:id

이미지 정보를 가져옵니다.

**Parameters**

| Parameter | Parameter Type | Data Type | Description |
| --------- | -------------- | --------- | ----------- |
| id        | Path           | string    | 파일 ID      |
| width (optional)     | Query| string    | 너비      |

**Response Example**

🟢 200: OK

```json
{
  "result": {
    "_id": "61e4befae9d0a1b730b8a0a2",
    "filePath": "1638610207000/IMG_0279.jpg",
    "dateTime": 1638610207000,
    "make": "Apple",
    "model": "iPhone 12",
    "orientation": 6,
    "pixelXDimension": 4032,
    "pixelYDimension": 3024
  }
}
```


---

## POST /api/image

이미지를 업로드합니다.

**Form Data Parameters**

| Name                | Type   | Description                        |
| ------------------- | ------ | ---------------------------------- |
| photo               | file   | 5MB 이하의 JPG, PNG, GIF 파일      |
| exifData (optional) | string | EXIF (JSON을 string으로 변환한 값) |

**Response Example**

201: Created

```json
{
  "message": "Uploaded IMG_0441.jpg successfully",
  "result": {
    "filePath": "1645192866662/IMG_0441.jpg",
    "dateTime": 1645192866662,
    "orientation": 1,
    "pixelXDimension": 4032,
    "pixelYDimension": 3024,
    "_id": "620fa6a3a1f95d95538439f3"
  }
}
```

---

## DELETE /api/image/:filePath

이미지를 삭제합니다.

**Path Parameters**

| Name     | Type   | Description |
| -------- | ------ | ----------- |
| filePath | string | 파일 경로   |

**Response Example**

200: OK

```json
{
  "message": "Deleted 1645192909423/IMG_0441.jpg successfully"
}
```

---

# 이미지 2

## GET /image/:filePath

최적화된 이미지를 가져옵니다.

w, h를 쿼리 파라미터로 넘기면, 그에 맞는 너비와 높이를 가진 이미지를 가져올 수 있습니다. (GIF 파일은 w, h 쿼리 파라미터로 크기를 지정할 수 없으며, 원본 이미지를 가져옵니다.)

w 또는 h가 원본 이미지의 너비 또는 높이보다 크다면, 결과 이미지의 크기는 자동으로 원본 이미지의 너비 또는 높이가 됩니다.

**Path Parameters**

| Name     | Type   | Description |
| -------- | ------ | ----------- |
| filePath | string | 파일 경로   |

**Query Parameters**

| Name         | Type   | Description |
| ------------ | ------ | ----------- |
| w (optional) | number | 너비        |
| h (optional) | number | 높이        |

---

## GET /image/original/:filePath

이미지 원본을 가져옵니다.

**Path Parameters**

| Name     | Type   | Description |
| -------- | ------ | ----------- |
| filePath | string | 파일 경로   |
