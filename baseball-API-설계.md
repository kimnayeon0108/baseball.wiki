### 팀정보 
- GET
- /teams
```
[
    {
        "id": 1,
        "name": "KIA 타이거즈",
        "members": [
            {
                "id": 1,
                "name": "이창진",
                "position": "타자"
            },
            {
                "id": 2,
                "name": "김유신",
                "position": "타자"
            },
            {
                "id": 3,
                "name": "김선빈",
                "position": "타자"
            },
            {
                "id": 4,
                "name": "박정우",
                "position": "타자"
            },
            {
                "id": 5,
                "name": "최형우",
                "position": "타자"
            },
            {
                "id": 6,
                "name": "나지완",
                "position": "타자"
            },
            {
                "id": 7,
                "name": "김태진",
                "position": "타자"
            },
            {
                "id": 8,
                "name": "이진영",
                "position": "타자"
            },
            {
                "id": 9,
                "name": "최원준",
                "position": "타자"
            }
        ]
    },
    {
        "id": 2,
        "name": "NC 다이노즈",
        "members": [
            {
                "id": 10,
                "name": "박민우",
                "position": "타자"
            },
            {
                "id": 11,
                "name": "나성범",
                "position": "타자"
            },
            {
                "id": 12,
                "name": "박준영",
                "position": "타자"
            },
            {
                "id": 13,
                "name": "박석민",
                "position": "타자"
            },
            {
                "id": 14,
                "name": "이명기",
                "position": "타자"
            },
            {
                "id": 15,
                "name": "구창모",
                "position": "타자"
            },
            {
                "id": 16,
                "name": "애런 알테어",
                "position": "타자"
            },
            {
                "id": 17,
                "name": "모창민",
                "position": "타자"
            },
            {
                "id": 18,
                "name": "김민수",
                "position": "타자"
            }
        ]
    }
]
```

### 선수별 게임 record
- GET
- /teams/{teamId}/records
```
{
    "teamId": 1,
    "records": [
        {
            "name": "오재일",
            "position": "타자",
            "atBat": 3,
            "hit": 1,
            "out": 1,
            "average": 3.0
        },
        {
            "name": "구자욱",
            "position": "타자",
            "atBat": 3,
            "hit": 1,
            "out": 1,
            "average": 3.0
        },
        {
            "name": "박해민",
            "position": "타자",
            "atBat": 3,
            "hit": 1,
            "out": 1,
            "average": 3.0
        },
        {
            "name": "김상수",
            "position": "타자",
            "atBat": 3,
            "hit": 1,
            "out": 1,
            "average": 3.0
        },
        {
            "name": "이학주",
            "position": "타자",
            "atBat": 3,
            "hit": 1,
            "out": 1,
            "average": 3.0
        },
        {
            "name": "오승환",
            "position": "타자",
            "atBat": 3,
            "hit": 1,
            "out": 1,
            "average": 3.0
        },
        {
            "name": "호세 피렐라",
            "position": "타자",
            "atBat": 3,
            "hit": 1,
            "out": 1,
            "average": 3.0
        },
        {
            "name": "김지찬",
            "position": "타자",
            "atBat": 3,
            "hit": 1,
            "out": 1,
            "average": 3.0
        },
        {
            "name": "강민호",
            "position": "타자",
            "atBat": 3,
            "hit": 1,
            "out": 1,
            "average": 3.0
        }
    ]
}
```