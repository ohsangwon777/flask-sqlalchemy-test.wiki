### 설명
```python

```
```console

```
### 세션 변경값 추적
```python
@db_test_api.route('/request_1')
class Request_1(Resource):
    def get(self):

        new_model = SessionTestModel(name='lee', desc='hoho')
        db.session.add(new_model)

        model_han = SessionTestModel.query.filter_by(name='han').first()
        model_han.desc = 'jehyun-moded'

        model_oh = SessionTestModel.query.filter_by(name='oh').first()
        db.session.delete(model_oh)

        logger.info('session.new : {}'.format(db.session.new))
        logger.info('session.dirty : {}'.format(db.session.dirty))
        logger.info('session.deleted : {}'.format(db.session.deleted))

        db.session.flush()
        logger.info('플러시 완료')

        logger.info('session.new : {}'.format(db.session.new))
        logger.info('session.dirty : {}'.format(db.session.dirty))
        logger.info('session.deleted : {}'.format(db.session.deleted))

        return 200
```
```console
[INFO] session.new : IdentitySet([<SessionTestModel (transient 113757904)>])
[INFO] session.dirty : IdentitySet([<SessionTestModel 16>])
[INFO] session.deleted : IdentitySet([<SessionTestModel 1>])
[INFO] session.flush()호출
[INFO] session.new : IdentitySet([])
[INFO] session.dirty : IdentitySet([])
[INFO] session.deleted : IdentitySet([])
```
한 스코프의 세션에 추가, 변경, 삭제되는 모델 인스턴스들은 세션의 `new`, `dirty`, `deleted`속성값으로 추적/확인할 수 있다.

flush, commit(commit을 하면 반드시 직전에 flush를 수행)시 세션의 변경값이 적용된다.
### flush란
```python
@db_test_api.route('/request_1')
class Request_1(Resource):
    def get(self):

        new_model = SessionTestModel(name='han', desc='jehyun')

        db.session.add(new_model)

        logger.info('session.new : {}'.format(db.session.new))

        model = SessionTestModel.query.filter_by(name='han').first()

        logger.info('model : {}'.format(model))

        return 200
```
```console
[INFO] session.new : IdentitySet([<SessionTestModel (transient 115920592)>])
[INFO] model : None
```
```python
@db_test_api.route('/request_1')
class Request_1(Resource):
    def get(self):

        new_model = SessionTestModel(name='han', desc='jehyun')

        db.session.add(new_model)

        logger.info('session.new : {}'.format(db.session.new))

        # 플러시
        db.session.flush()

        model = SessionTestModel.query.filter_by(name='han').first()

        logger.info('model : {}'.format(model))

        return 200
```
```console
[INFO] session.new : IdentitySet([<SessionTestModel (transient 121364144)>])
[INFO] model : <SessionTestModel 15>
```
flush를 했을때는 세션의 ORM 매핑이 갱신된다.

flush를 해도 DB에는 적용되지 않는다.
### flush는 new를 반영하지 않는다.
```python
@db_test_api.route('/request_1')
class Request_1(Resource):
    def get(self):

        new_model = SessionTestModel(name='han', desc='jehyun')

        db.session.add(new_model)

        logger.info('session.new : {}'.format(db.session.new))

        db.session.flush()

        return 200
```
```console
[INFO] session.new : IdentitySet([<SessionTestModel (transient 117034608)>])
```
### flush는 dirty를 반영하지 않는다.
```python
@db_test_api.route('/request_1')
class Request_1(Resource):
    def get(self):

        model = SessionTestModel.query.filter_by(name='oh').first()
  
        model.desc = 'sangwon-changed'

        logger.info('session.dirty : {}'.format(db.session.dirty))

        db.session.flush()

        return 200
```
```console
[INFO] session.dirty : IdentitySet([<SessionTestModel 1>])
```
session.dirty에는 추가되었으나 실제로 데이터베이스 값은 바뀌지 않는다.