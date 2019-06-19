# APIs
| Url                                    | Method | Payload            | Work                    |
| -------------------------------------- | ------ | ------------------ | ----------------------- |
| login/                                 | POST   | username, password | LOGIN                   |
| logout/                                | POST   | -                  | LOGOUT                  |
| register/                              | POST   | nickname           | REGISTER                |
| signout/                               | POST   | -                  | SIGNOUT                 |
| user_setting/                          | PUT    | nickname           | Update UserSetting      |
| groups/                                | GET    | -                  | Get user's Groups       |
| groups/                                | POST   | name, info         | Create user's Group     |
| groups/1/                              | GET    | -                  | Get a Group             |
| groups/1/                              | DELETE | -                  | Delete user in a Group  |
| openclose_group/?groupId=1             | GET    | -                  | Open or Close Group     |
| join_group/?groupId=1                  | GET    | -                  | Join token's Group      |
| get_sum/?groupId=1                     | GET    | -                  | Get sum of fines        |
| set_attendance_fine/                   | GET    | -                  | Set fine for attendance |
| set_attendance_fine/                   | GET    | -                  | Set fine for attendance |
| group_notices/?groupId=1               | GET    | -                  | Get GroupNotices        |
| group_notices/?groupId=1               | POST   | title, contents    | Create GroupNotice      |
| group_notices/1/?groupId=1             | GET    | -                  | Get a GroupNotice       |
| group_notices/1/?groupId=1             | DELETE | -                  | Delete a GroupNotice    |
| group_notices_few/?groupId=1&num=1     | GET    | -                  | Get few GroupNotices    |
| meetings/?groupId=1                    | GET    | -                  | Get Meetings            |
| meetings/?groupId=1                    | POST   | time, info         | Create Meeting          |
| meetings/1/?groupId=1                  | GET    | -                  | Get a Meeting           |
| meetings/1/?groupId=1                  | DELETE | -                  | Delete a Meeting        |
| meetings_few/?groupId=1&num=1 | GET    | -                  | Get few Meetings  |
| meeting_notices/?meetingId=1           | GET    | -                  | Get MeetingNotices      |
| meeting_notices/?meetingId=1           | POST   | title, contents    | Create MeetingNotice    |
| meeting_notices/1/?meetingId=1         | GET    | -                  | Get a MeetingNotice     |
| meeting_notices/1/?meetingId=1         | DELETE | -                  | Delete a MeetingNotice  |
| meeting_notices/1/?meetingId=1         | DELETE | -                  | Delete a MeetingNotice  |
| get_sum/?groupId=1 | GET    | -                  | Get sum of fines in the StudyGroup |
| attendance/?meetingId=1                | GET    | -                  | Get an Attendance       |
| attendance/                            | POST   | userId, meetingId  | Toggle an Attendance    |
| meeting_fine/?meetingId=1 | POST   | userId, meetingId  | Get a meeting's fines |
| manage_fine/?userId=1&meetingId=1&policyId=1 | POST   | userId, meetingId  | Toggle fine |
| my_group_fines/?groupId=1    | POST   | userId, meetingId  | Get a group's user's fines |
| my_meeting_fines/?meetingId=1 | POST   | userId, meetingId  | Get a meeting's user's fines |
| policies/?groupId=1                    | GET    | -                  | Get Policies    |
| policies/?groupId=1                    | POST   | name, info, amount | Create Policies |
| policies/1/?groupId=1                  | GET    | -                  | Get a Policy |
| policies/1/?groupId=1                  | UPDATE | -                  | Delete a Policy  |