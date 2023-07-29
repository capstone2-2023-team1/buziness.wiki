<html>
<body>
<!--StartFragment--><h3>Convert</h3>


method | end-point | request | response | description
-- | -- | -- | -- | --
post | /video | mask_id, userIdx, video | video_url, mesh_url | 기능서버에 변환 요청을 보내고 db서버에 작업 데이터 저장
get | /video/:userIdx |   | List<video_url> | 유저가 업로드한 비디오 목록을 반환
get | /rendering/:userIdx |   | List<mesh_url> | 유저가 요청한 결과물 목록을 반환


<!--EndFragment-->
</body>
</html>