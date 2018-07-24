### 페어 방식
 - 단계별로 - but 유동적

### Git Commit Convention
 -  기본적으로 Udacity style을 따른다.(https://udacity.github.io/git-styleguide/)
 -  영어로 작성하되 본문은 bullet 형식.
 - Example

  ```
     feat: Summarize changes in around 50 characters or less

     - Bullet points are okay, too
     - Typically a hyphen or asterisk is used for the bullet, preceded by a single space, with blank lines in 
        between, but conventions vary here
  ```

### Commit 전 할 일(필수)
 - Formatting (command + option + l)
 - Optimize Import (ctrl + option + o)

### Domain Model 설계
![model 다이어그램](https://user-images.githubusercontent.com/3901276/43073618-4036001a-8eb5-11e8-80b5-8ea01bd91e1a.png)



### Lombok 사용
 - Getter/Setter 정의, Equals/Hashcode 재정의 등 단순 반복적인 작업을 어노테이션으로 자동화하기위해 Lombok 라이브러리를 사용한다.
 - 참고링크: http://kwonnam.pe.kr/wiki/java/lombok

### API
 - Swagger를 사용해 문서를 자동화한다.
 - API response 구조
 - Response 전용 DTO 객체를 정의해 사용한다.

형식은 다음과 같다. 
```
{
	“data”: [
		{
			…
		}, 
		{
			…
		}
	],
	“error”: [
		{
			“field”: “email”,
			“message”: “asdf”
		},
		{
			“field”: “email”,
			“message”: “asdf”
		}  // 에러 발생했을 때만 포함
	],
	“message”: “” // 성공시 필요한 메세지 있을시 첨부
}
```
