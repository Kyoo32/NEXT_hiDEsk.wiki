
flask 어플리케이션에서 페이스 북 로그인을 사용하려면, 페이스북이 이용하는 OAuth API 를 이용해야 함. 

1. facebook에 우리 서비스를 등록한다.  
 - 그럼 app ID와 비밀키를 받음. 

2. 서버 내부에서 OAuth클래스 객체를 생성하여 데이터 처리.
  
  
여기서 2번을 쉽게 처리해주는 라이브러리가 몇개 있는데,   
1) OAuth 의 API 를 그대로 사용해서 구현.
```python
FACEBOOK_APP_ID = '000000000000000'
FACEBOOK_APP_SECRET = '0a0b0c00000000000000000000x0y0z0'

oauth = OAuth()

facebook = oauth.remote_app('facebook',
    base_url='https://graph.facebook.com/',
    request_token_url=None,
    access_token_url='/oauth/access_token',
    authorize_url='https://www.facebook.com/dialog/oauth',
    consumer_key=FACEBOOK_APP_ID,
    consumer_secret=FACEBOOK_APP_SECRET,
    request_token_params={'scope': ('email, ')}
)
```
  
2) flask-social 라이브러리
 - 구글 검색에 첫번째로 나오는걸 봐서 가장 대중적인 방법인듯.  
 - 근데 SQALchemy 라이브러리를 또 얹어야 함. (데이터 베이스 종류에 관계없이 DB 통합 추상화 API인듯.)  
  
3) authomatic 라이브러리
 - 깃헙에서 포크해서 받으면 됨. 특별히 나른 라이브러리 안써도 됨.  
 - 라이브러리 크기가 우리 프로젝트 보다 훨씬 클듯.. ㅠ  
  
4) flask-OpenID 라이브러리
 - 오픈아이디쓰는 서비스들을 많이 모아놓음.  
 - flask-social 보다 많음  
  
어느걸로 할까 하는데..  
아무래도 공부를 위해서는 1번이겠지?  
근데 SQLAlchemy도 겁나 많이 쓰는 라이브러리인가봐.. 배워놔도 괜찮겠다 싶어용  
