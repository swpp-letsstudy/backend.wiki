Welcome to the backend wiki!


# URL

Url | GET | POST | PUT | DELETE
-- | -- | -- | -- | --
login/ | - | login | - | -
logout/ | - | logout | - | -
register/ | - | register | - | -

Url | GET | POST | PUT | DELETE
-- | -- | -- | -- | --
study_groups/ | study_groups | create_group | - | -
study_groups/<int:pk>/ | study_group_detail | - | e | a
join_study_group/<int:pk> | d | a | e | a
study_meetings/ | d | a | e | a
study_meetings/<int:pk>/ | d | a | e | a
attendances/ | d | a | e | a

details
login/
```javascript
{username: "user1", password: "1234"}
```

