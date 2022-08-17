![사업자테이블](https://user-images.githubusercontent.com/9441441/185146673-d7711417-d633-45ff-9407-936dbeab1402.png)


<html>
<body>
<!--StartFragment--><h2>MEMBER</h2>


필드 명 | 데이터 타입 | 기본 값 | 필드 설명 | 특이사항
-- | -- | -- | -- | --
id | int | notnull | id | auto_increment
email | varchar | notnull | 사용자 ID로 사용되는 이메일 |  
memberName | varchar | notnull | 회원 이름 |  
memberPW | varchar | notnull | 회원 비밀번호 |  
memberSex | varchar |   | 회원 성별 |  
memberCompany | int |   | 회원 회사 |  


<!--StartFragment--><h2>COMPANY</h2>


필드 명 | 데이터 타입 | 기본 값 | 필드 설명 | 특이사항
-- | -- | -- | -- | --
id | int | notnull | id | auto_increment
company_code | int | notnull | 회사 코드 |  
company_name | varchar |   | 회사 명 |  
company_type | int |   | 회사의 업종 |  
company_location | int |   | 회사의 지역 |  



<!--StartFragment--><h2>SECTOR</h2>


필드 명 | 데이터 타입 | 기본 값 | 필드 설명 | 특이사항
-- | -- | -- | -- | --
id | int | notnull | id | auto_increment
sector_code | int | notnull | 업종 코드 |  
sector_name | varchar |   | 업종 |  


<!--StartFragment--><h2>LOCATION</h2>


필드 명 | 데이터 타입 | 기본 값 | 필드 설명 | 특이사항
-- | -- | -- | -- | --
id | int | notnull | id | auto_increment
location_code | int | notnull | 지역 코드 |  
location_name | varchar |   | 지역 명 |  


<!--EndFragment-->
</body>
</html>