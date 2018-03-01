# Pycharm 사용 시 설정
- 기본적으로 Pycharm IDE 를 사용하기 정해 프로젝트 시 필요한 Pycharm 설정을 기록해 둔다
- 단축키로 사용한 설명을 하지 않는다. 단축키는 상황에 따라 다름으로 메뉴를 통해 설명 하되 그게 불가능 한 경우에만 사용
- 특정 값을 나타내는 변수명(?) 간은 것은 `${변수명}` 과 같은 식으로 `${}` 를 사용한다.

## venv 설정
- 가상환경은 Pycharm 에서 만들어 줄 수도 있고 cli 환경에서 만들어 줄 수 도 있음
- settings 에서 Project:MyBook > Project Interpreter 에 들어가 톱니바퀴 아이콘을 클릭
- Add Local 을 선택하고 새창이 뜨는데 왼쪽에 Virtualenv Environment 선택함
- 새로 생성하는 경우 New environment 를 생성 이미 만든 경우 Existing environment 선택
- 다음은 너의 몫....
- 설정을 하고 나면 - 터미널에서 띄우면 가상환경에서 작업됨 
- `(${venv 폴더명})` 이 앞에 붙어 있는 것을 볼 수 있음

## djang 설정
- settings 에서 Languages & Frameworks > Django 선택
- `Enable Django Support` 체크박스를 체크함
- Django project root 를 설정함 `/MyBook/mybook` 으로 설정
- Settings 을 mybook/settings.py 로 설정
- 그러면 자동완성이 잘 됨
  - `User.` 하면 `save()`, `objects` 같은 것들이 자동완성목록에 보임

## 러너 설정