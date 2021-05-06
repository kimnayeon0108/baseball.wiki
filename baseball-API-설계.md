### 팀정보 
- GET
- /teams
```
[
    {
        "id": 1,
        "name": "삼성 라이온즈",
        "members": [
            {
                "id": 2,
                "name": "김지찬",
                "position": "타자"
            },
            {
                "id": 3,
                "name": "오승환",
                "position": "타자"
            },
            {
                "id": 5,
                "name": "강민호",
                "position": "타자"
            },
            {
                "id": 7,
                "name": "오재일",
                "position": "타자"
            },
            {
                "id": 1,
                "name": "김상수",
                "position": "타자"
            },
            {
                "id": 8,
                "name": "호세 피렐라",
                "position": "타자"
            },
            {
                "id": 6,
                "name": "박해민",
                "position": "타자"
            },
            {
                "id": 4,
                "name": "구자욱",
                "position": "타자"
            },
            {
                "id": 9,
                "name": "이학주",
                "position": "타자"
            }
        ]
    },
    {
        "id": 2,
        "name": "SSG 랜더스",
        "members": [
            {
                "id": 11,
                "name": "고종욱",
                "position": "타자"
            },
            {
                "id": 15,
                "name": "김강민",
                "position": "타자"
            },
            {
                "id": 17,
                "name": "이태양",
                "position": "타자"
            },
            {
                "id": 13,
                "name": "최정",
                "position": "타자"
            },
            {
                "id": 14,
                "name": "제이미 로맥",
                "position": "타자"
            },
            {
                "id": 12,
                "name": "김성현",
                "position": "타자"
            },
            {
                "id": 10,
                "name": "최주환",
                "position": "타자"
            },
            {
                "id": 18,
                "name": "한유섬",
                "position": "타자"
            },
            {
                "id": 16,
                "name": "추신수",
                "position": "타자"
            }
        ]
    }
]
```

### game 매칭 정보
- GET
- /games
```
[
    {
        "id": 1,
        "homeTeamName": "삼성 라이온즈",
        "awayTeamName": "SSG 랜더스"
    },
    {
        "id": 2,
        "homeTeamName": "키움 히어로즈",
        "awayTeamName": "LG 트윈스"
    },
    {
        "id": 3,
        "homeTeamName": "한화 이글스",
        "awayTeamName": "NC 다이노즈"
    },
    {
        "id": 4,
        "homeTeamName": "KIA 타이거즈",
        "awayTeamName": "두산 베어스"
    },
    {
        "id": 5,
        "homeTeamName": "kt wiz",
        "awayTeamName": "롯데 자이언츠"
    }
]
```

### 팀별 score 조회
- GET
- /games/{gameId}/scores
```
{
    "teamId": 1,
    "scores": [
        {
            "inningNumber": 1,
            "score": 1
        },
        {
            "inningNumber": 2,
            "score": 1
        }
    ]
}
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