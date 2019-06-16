# Todos
User tag 추가
Group tag 달기
tag 기반 추천 기능

# APIs
Url | Method | Payload | Work
-- | -- | -- | --
login/ | POST | username, password | LOGIN
logout/ | POST | - | LOGOUT
register/ | POST | username, password, nickname | REGISTER
signout/ | POST | - | SIGNOUT
user_setting/ | GET | - | Get UserSetting
user_setting/ | PUT | {username, password}, nickname | Update UserSetting
groups/ | GET | - | Get user's Groups
groups/ | POST | name, info | Create user's Group
groups/1/ | GET | - | Get a Group
groups/1/ | PUT | name, info | Update a Group
groups/1/ | DELETE | - | Delete user in a Group
join_group/?token=jq2v | GET | - | Join token's Group
openclose_group/?groupId=1 | GET | - | Open or Close Group
group_notices/?groupId=1 | GET | - | Get GroupNotices
group_notices/?groupId=1 | POST | title, contents | Create GroupNotice
group_notices/1/?groupId=1 | GET | - | Get a GroupNotice
group_notices/1/?groupId=1 | PUT | title, contents | Update a GroupNotice
group_notices/1/?groupId=1 | DELETE | - | Delete a GroupNotice
meetings/?groupId=1 | GET | - | Get Meetings
meetings/?groupId=1 | POST | time, info | Create Meeting
meetings/1/?groupId=1 | GET | - | Get a Meeting
meetings/1/?groupId=1 | PUT | time, info | Update a Meeting
meetings/1/?groupId=1 | DELETE | - | Delete a Meeting
meeting_notices/?meetingId=1 | GET | - | Get MeetingNotices
meeting_notices/?meetingId=1 | POST | title, contents | Create MeetingNotice
meeting_notices/1/?meetingId=1 | GET | - | Get a MeetingNotice
meeting_notices/1/?meetingId=1 | PUT | title, contents | Update a MeetingNotice
meeting_notices/1/?meetingId=1 | DELETE | - | Delete a MeetingNotice
attendance/ | GET | - | Toggle an Attendance
policies/?groupId=1 | GET | - | Get PolicySettings
policies/?groupId=1 | POST | name, amount | Create PolicySetting
policies/1/?groupId=1 | GET | - | Get a PolicySetting
policies/1/?groupId=1 | PUT | name, amount | Update a PolicySetting
policies/1/?groupId=1 | UPDATE | - | Delete a PolicySetting
meeting_fines/?meetingId=1 | GET | - | Get MeetingFines
meeting_fines/?meetingId=1 | POST | name, policy, [fines] | Create MeetingFine
meeting_fines/1/?meetingId=1 | GET | - | Get a MeetingFine
meeting_fines/1/?meetingId=1 | PUT | name, policy, [fines] | Update a MeetingFine
meeting_fines/1/?meetingId=1 | DELETE | - | Delete a MeetingFine


# Need to Add
Url | Method | Payload | Work
-- | -- | -- | --
group_files/?groupId=1 | GET | - | Get GroupFiles
meeting_files/?meetingId=1 | GET | - | Get MeetingFiles
files/1/ | GET | - | Get File
files/1/ | PUT | - | Update File
files/1/ | DELETE | - | Delete File
group_tests/?groupId=1 | GET | - | Get GroupTests
meeting_tests/?meetingId=1 | GET | - | Get MeetingTests
tests/1/ | GET | - | Get Test
tests/1/ | PUT | - | Update Test
tests/1/ | DELETE | - | Delete Test



