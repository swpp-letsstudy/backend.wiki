# Without Login
## LOGIN page : /login
### 1. APIs
- "Login" 버튼 누를 때
> POST login/
> ```javascript
> { username, password }
> ```


### 2. Redirect
- "if you don't have an account..." 링크 누를 때
> => REGISTER page
----------



## REGISTER page : /register
### 1. APIs
- "Register" 버튼 누를 때
> POST register/
> ```javascript
> { username, password }
> ```


### 2. Redirect
- "if you already have an account..."
> => LOGIN page
----------





# With LOGIN (need auth header)
> ### Logout API
> POST logout/

## GROUP_LIST page : /groups
### 1. APIs
- Constructor
> GET study_groups/

- "가입" 버튼 누를 때
> GET [input_url]


### 2. Redirect
- "Group1" 누를 때
> => GROUP_DETAIL page

- "설정" 버튼 누를 때
> => USER_SETTING page
----------



## USER_SETTING page : /setting
### 1. APIs
- Constructor
> GET user_setting/

- "저장" 버튼 누를 때
> POST user_setting/
```javascript
{ username, password, nickname }
```

- "탈퇴" 버튼 누를 때
> POST sign_out/


### 2. Redirect
- "뒤로" 버튼 누를 때
> GROUP_LIST page
----------



## GROUP_DETAIL page : /groups/:id
### 1. APIs
- Constructor
> GET study_groups/<int:pk>/


### 2. Redirect
- "뒤로" 버튼 누를 때
> => GROUP_LIST page

- 캘린더의 날짜 누를 때
> => MEETING_DETAIL

- 공지 "더보기" 버튼 누를 때
> => GROUP_NOTICE_LIST page

- "TEST" 버튼 누를 때
> => GROUP_TEST_LIST page

- "Chatting" 버튼 누를 때
> => CHATTING page

- "그룹 설정" 버튼 누를 때
> => GROUP_SETTING page

- "Files" 버튼 누를 때
> => GROUP_FILE_LIST page
----------



## CHATTING page : /chatting?groupID=<id>
### ???
Things to do
----------



## GROUP_SETTING page : /setting?groupID=<id>
### 1. APIs
- Constructor
> GET group_setting/, groupID=<id>

- "저장" 버튼 누를 때
> POST group_setting/, groupID=<id>
```javascript
{ name, info, ... }
```

- "탈퇴" 버튼 누를 때
> DELETE study_groups/, groupID=<id>


### 2. Redirect
- "뒤로" 버튼 누를 때
> => GROUP_DETAIL page
----------



## GROUP_FILE_LIST page : /files?groupID=<id>
### 1. APIs
- Constructor
> GET study_files/, groupID=<id>

- 특정 파일 업로드
> ???

- 특정 파일 다운로드
> ???

- 특정 파일 삭제
> ???


### 2. Redirect
- "뒤로" 버튼 누를 때
> => GROUP_DETAIL page
----------




## GROUP_TEST_LIST page : /tests?groupID=<id>
### 1. APIs
- Constructor
> GET study_tests/, groupID=<id>

- ???
> ???


### 2. Redirect
- "뒤로" 버튼 누를 때
> => GROUP_DETAIL page
----------




## TEST_DETAIL page : /tests/:id
### 1. APIs
- Constructor
> GET study_tests/<int:pk>/


### 2. Redirect
- "뒤로" 버튼 누를 때
> => GROUP_DETAIL page or MEETING_DETAIL page
> (depend on where TEST_DETAIL page come from)
----------



## GROUP_NOTICE_LIST page : /notices?groupID=<id>
### 1. APIs
- Constructor
> GET study_notices/, groupID=<id>


### 2. Redirect
- "뒤로" 버튼 누를 때
> => GROUP_DETAIL page

- "Notice1" 버튼 누를 때
> => GROUP_NOTICE_DETAIL page

- "글쓰기" 버튼 누를 때
> => GROUP_NOTICE_CREATE page
----------



## GROUP_NOTICE_DETAIL page : /notices/:id?groupID=<id>
### 1. APIs
- Constructor
> GET study_notices/<int:pk>/, groupID=<id>

- "삭제" 버튼 누를 때
> DELETE study_notices/<int:pk>/



### 2. Redirect
- "뒤로" 버튼 누를 때
> => GROUP_NOTICE_LIST page

- "수정" 버튼 누를 때
> => GROUP_NOTICE_EDIT page
----------



## GROUP_NOTICE_CREATE page : /create_notices/?groupID=<id>
### 1. APIs
- "저장" 버튼 누를 때
> POST study_notices/, groupID=<id>
> ```javascript
> { title, contents }
> ```


### 2. Redirect
- "취소" 버튼 누를 때
> => GROUP_NOTICE_LIST page
----------



## GROUP_NOTICE_EDIT page : /edit_notices/:id?groupID=<id>
### 1. APIs
- Constructor
> GET study_notices/<int:pk>/, groupID=<id>

- "저장" 버튼 누를 때
> PUT study_notices/<int:pk>/, groupID=<id>
> ```javascript
> { title, contents }
> ```

- "수정" 버튼 누를 때
> PUT study_notices/<int:pk>/
> ```javascript
> { title, contents }
> ```

### 2. Redirect
- "뒤로" 버튼 누를 때
> => GROUP_DETAIL page
----------



