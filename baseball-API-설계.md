### 팀정보 조회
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

### game 조회
- GET
- /games
```
[
    {
        "id": 1,
        "homeTeamName": "KIA 타이거즈",
        "awayTeamName": "NC 다이노즈"
    },
    {
        "id": 2,
        "homeTeamName": "삼성 라이온즈",
        "awayTeamName": "한화 이글스"
    },
    {
        "id": 3,
        "homeTeamName": "두산 베어스",
        "awayTeamName": "롯데 자이언츠"
    },
    {
        "id": 4,
        "homeTeamName": "SSG 랜더스",
        "awayTeamName": "LG 트윈스"
    },
    {
        "id": 5,
        "homeTeamName": "키움 히어로즈",
        "awayTeamName": "kt wiz"
    }
]
```

### 선수별 record 추가
- POST
- /teams/{teamId}/{memberId}/record
```
{
    "atBat": 4,
    "hit": 2,
    "out": 2
}
```

### 선수별 게임 record 조회 (Game 단위로 조회)
- GET
- /games/{gameId}/members
- 아직 record가 없는 선수들의 atBat, hit, out은 0을 갖도록(프론트 요청)
```
{
  gameId: 1,
  home: [
    {
      id: 1,
      name: "김선빈",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 2,
      name: "김태진",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 3,
      name: "박정우",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 4,
      name: "최원준",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 5,
      name: "최형우",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 6,
      name: "이진영",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 7,
      name: "나지완",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 8,
      name: "이창진",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 9,
      name: "김유신",
      position: "투수",
      atBat: 0,
      hit: 0,
      out: 0
    },
  ],
  away: [
    {
      id: 10,
      name: "박민우",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 11,
      name: "김민수",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 12,
      name: "박석민",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 13,
      name: "나성범",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 14,
      name: "이명기",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 15,
      name: "구창모",
      position: "투수",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 16,
      name: "애런 알테어",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 17,
      name: "모창민",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
    {
      id: 18,
      name: "박준영",
      position: "타자",
      atBat: 0,
      hit: 0,
      out: 0
    },
  ],
}
```
### 팀별 score 추가
- POST
- /games/{teamId}/score
```
{
    "inningNumber": 1,
    "score": 1
}
```

### 팀별 score 조회
- GET
- /games/{gameId}/scores
```
{
    "gameId": 1,
    "teamScores": [
        {
            "teamId": 1,
            "teamName": "KIA 타이거즈",
            "scores": [
                {
                    "inningNumber": 1,
                    "score": 1
                },
                {
                    "inningNumber": 2,
                    "score": 0
                }
            ]
        },
        {
            "teamId": 2,
            "teamName": "NC 다이노즈",
            "scores": [
                {
                    "inningNumber": 1,
                    "score": 1
                }
            ]
        }
    ]
}
```

### 게임 종료시 데이터 삭제
- DELETE
- /games
