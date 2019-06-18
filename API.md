# APIs
| Url                                     | Method | Payload               | Work                    |
| --------------------------------------- | ------ | --------------------- | ----------------------- |
| login/                                  | POST   | username, password    | LOGIN                   |
| logout/                                 | POST   | -                     | LOGOUT                  |
| register/                               | POST   | nickname              | REGISTER                |
| signout/                                | POST   | -                     | SIGNOUT                 |
| user_setting/                           | GET    | -                     | Get UserSetting         |
| user_setting/                           | PUT    | nickname              | Update UserSetting      |
| groups/                                 | GET    | -                     | Get user's Groups       |
| groups/                                 | POST   | name, info            | Create user's Group     |
| groups/1/                               | GET    | -                     | Get a Group             |
| groups/1/                               | DELETE | -                     | Delete user in a Group  |
| join_group/?groupId=1                   | GET    | -                     | Join token's Group      |
| get_sum/?groupId=1                      | GET    | -                     | Get sum of fines        |
| openclose_group/?groupId=1              | GET    | -                     | Open or Close Group     |
| set_attendance_fine/                    | GET    | -                     | Set fine for attendance |
| group_notices_few/?groupId=1&num=1      | GET    | -                     | Get few GroupNotices    |
| meeting_notices_few/?meetingId=1&num=1  | GET    | -                     | Get few MeetingNotices  |
| group_notices/?groupId=1                | GET    | -                     | Get GroupNotices        |
| group_notices/?groupId=1                | POST   | title, contents       | Create GroupNotice      |
| group_notices/1/?groupId=1              | GET    | -                     | Get a GroupNotice       |
| group_notices/1/?groupId=1              | DELETE | -                     | Delete a GroupNotice    |
| meetings/?groupId=1                     | GET    | -                     | Get Meetings            |
| meetings/?groupId=1                     | POST   | time, info            | Create Meeting          |
| meetings/1/?groupId=1                   | GET    | -                     | Get a Meeting           |
| meetings/1/?groupId=1                   | DELETE | -                     | Delete a Meeting        |
| meeting_notices/?meetingId=1            | GET    | -                     | Get MeetingNotices      |
| meeting_notices/?meetingId=1            | POST   | title, contents       | Create MeetingNotice    |
| meeting_notices/1/?meetingId=1          | GET    | -                     | Get a MeetingNotice     |
| meeting_notices/1/?meetingId=1          | DELETE | -                     | Delete a MeetingNotice  |
| attendance/?meetingId=1                 | GET    | -                     | Get an Attendance       |
| attendance/                             | POST   | userId, meetingId     | Toggle an Attendance    |
| policies/?groupId=1                     | GET    | -                     | Get PolicySettings      |
| policies/?groupId=1                     | POST   | name, info, amount    | Create PolicySetting    |
| policies/1/?groupId=1                   | GET    | -                     | Get a PolicySetting     |
| policies/1/?groupId=1                   | PUT    | name, info, amount    | Update a PolicySetting  |
| policies/1/?groupId=1                   | UPDATE | -                     | Delete a PolicySetting  |
| meeting_fines/?meetingId=1              | GET    | -                     | Get MeetingFines        |
| meeting_fines/?meetingId=1              | POST   | name, policy, [fines] | Create MeetingFine      |
| meeting_fines/1/?meetingId=1            | GET    | -                     | Get a MeetingFine       |
| meeting_fines/1/?meetingId=1            | PUT    | name, policy, [fines] | Update a MeetingFine    |
| meeting_fines/1/?meetingId=1            | DELETE | -                     | Delete a MeetingFine    |
