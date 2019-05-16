Welcome to the backend wiki!

# Pages
## LOGIN
```/login```

POST
```javascript
{
    "username": [username],
    "password": [password],
}
```

### REGISTER
```/register```

## GROUP_LIST
### USER_SETTING

## GROUP_DETAIL
### GROUP_SETTING
### GROUP_TEST_LIST
### GROUP_FILE_LIST
### CHATTING
### GROUP_NOTICE_LIST
### GROUP_DETAIL_LIST

## MEETING_DETAIL
### MEETING_TEST_LIST
### MEETING_FILE_LIST
### MEETING_NOTICE_LIST
### MEETING_NOTICE_DETAIL

## TEST_DETAIL



# URL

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

## details
### login/ POST
```javascript
{"username": "user1", "password": "1234"}
```
### logout/ POST
헤더에 "Authorization": "Token akjhwekjqchwe" 붙여서 POST
### register/ POST
```javascript
{"username": "user1", "password": "1234"}
```
성공시 "successed" status=201, username이 있을 경우 "exist" status=

### study_groups/ GET
해당 유저가 속해있는 study groups 반환
### study_groups/ POST
```javascript
{"name": "group1", "info": "info1"}
```

