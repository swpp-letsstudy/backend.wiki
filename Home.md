Welcome to the backend wiki!


# URL
----------
### login/

- POST => response.data가 login 가능한지 확인하고 가능하다면 token, username, user_id 리턴
```javascript
{
    "username": [username],
    "password": [password],
}
```


### register/

- POST => response.data가 register 가능한지 확인하고 가능하다면 register 후 status 리턴
```javascript
{
    "username": [username],
    "password": [password],
}
```


----------
- 여기서부터는 모두 header에 Authorization이 필요하다
### logout/

- POST => logout


### study_groups/

- GET => 해당 유저가 속해있는 study groups 반환

- POST => data에 맞는 group 생성 후 해당 유저가 속해있는 study groups 반환
```javascript
{
    "name": "group1",
    "info": "info1",
}
```


### study_groups/<int:pk>/

- GET => 해당 유저, pk에 맞는 group detail 정보 반환

- DELETE => 해당하는 유저, pk에 맞는 group에서 유저 탈퇴 (owner일시 group 제거)


### join_study_group/<int:pk>/
- GET => pk에 맞는 group에 유저 가입


### user_settings/

- GET => user setting 정보 반환

- POST => user setting 저장 후 user setting 정보 반환
```javascript
{
    [USER_SETTINGS]
}
```


### group_setting/
- GET => user setting 정보 반환

- POST => user setting 저장 후 user setting 정보 반환
```javascript
{
    [USER_SETTINGS]
}
```


### group_files/?groupID=<id>/


### tests/?groupID=<id>/


###


### chatting/
- ???
----------
# Pages
----------
### LOGIN
```/login```

#### REGISTER
```/register```

### GROUP_LIST
```/study_groups```

#### USER_SETTING
### GROUP_DETAIL
#### GROUP_SETTING
#### GROUP_TEST_LIST
#### GROUP_FILE_LIST
#### CHATTING
#### GROUP_NOTICE_LIST
#### GROUP_DETAIL_LIST
### MEETING_DETAIL
#### MEETING_TEST_LIST
#### MEETING_FILE_LIST
#### MEETING_NOTICE_LIST
#### MEETING_NOTICE_DETAIL
### TEST_DETAIL















Url | GET | POST | PUT | DELETE
-- | -- | -- | -- | --
login/ | - | login | - | -
logout/ | - | logout | - | -
register/ | - | register | - | -

아래는 모두 header에 토큰이 필요하다.

Url | GET | POST | PUT | DELETE
-- | -- | -- | -- | --
study_groups/ | study_groups | create_group | - | -
study_groups/<int:pk>/ | study_group_detail | - | - | delete_study_group
join_study_group/<int:pk> | join_study_group | - | - | -
study_meetings/ | get_study_meetings | create_study_meeting | - | -
study_meetings/<int:pk>/ | get_study_meeting | - | - | delete_study_meeting
attendances/ | d | a | e | a


