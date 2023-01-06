### Authentication API
#### Owerview
Endpoints for providing and refreshing native Bearer Token of predefined admin users.
| METHOD | NAME | ENDPOINT | SECURED |
| ------ |:-    |:-        | :-----: |
| POST   | Authenticate            |`/auth`                                                                    | - |
| POST   | Refresh Token           |`/auth/refresh`                                                            | + |

***

### Participant API
#### Owerview
Endpoints for managing players and teams in system. Player contain detailed information about single participant, and team is a unique combination of two players.
| METHOD | NAME | ENDPOINT | SECURED |
| ------ |:-    |:-        | :-----: |
| GET    | Player                  |`/participants/players/{playerId}`                                         | - |
| POST   | Player                  |`/participants/players`                                                    | + |
| PATCH  | Player                  |`/participants/players/{playerId}`                                         | + |
| GET    | Players                 |`/participants/players?page=5&pageSize=10`                                 | - |
| GET    | Team                    |`/participants/teams/{teamId}`                                             | - |
| POST   | Team                    |`/participants/teams`                                                      | + |
| GET    | Teams                   |`/participants/teams?page=5&pageSize=10`                                   | - |

***

### Tournament API
#### Owerview
Endpoints for managing tournaments and its contests in system. Tournament contain detailed information about the event with linked contests items generated for each enrolled participant. Contest contains information about participants and score.
| METHOD | NAME | ENDPOINT | SECURED |
| ------ |:-    |:-        | :-----: |
| GET    | Tournament              |`/tournaments/{tournamentId}`                                              | - |
| POST   | Tournament              |`/tournaments`                                                             | + |
| PATCH  | Tournament              |`/tournaments/{tournamentId}`                                              | + |
| DELETE | Tournament              |`/tournaments/{tournamentId}`                                              | + |
| GET    | Tournaments             |`/tournaments?page=5&pageSize=10`                                          | - |
| POST   | Tournament Participants |`/tournaments/{tournamentId}/participants`                                 | + |
| DELETE | Tournament Participants |`/tournaments/{tournamentId}/participants/{participantId}?techDefeat=false`| + |
| GET    | Contest                 |`/tournaments/{{tournamentId}}/contest/{{contestId}}`                      | - |
| POST   | Contest Score           |`/tournaments/{tournamentId}/contest/{contestId}/score`                    | + |
| PATCH  | Contest Score           |`/tournaments/{tournamentId}/contest/{contestId}/score`                    | + |
| PATCH  | Contest Tech Defeat     |`/tournaments/{{tournamentId}}/contest/{{contestId}}/techDefeat`           | + |

***

### Warnings
* ###### `TEAM_NOT_FOUND`
* ###### `PLAYER_NOT_FOUND`
* ###### `PARTICIPANT_DUPLICATION`
* ###### `UNSUPPORTED_RESOURCE_TYPE`
* ###### `PAGE_OUT_OF_LOWER_RANGE`
* ###### `PAGE_OUT_OF_UPPER_RANGE`
* ###### `PAGE_SIZE_OUT_OF_RANGE`

***

### Errors
* ###### `TOURNAMENT_NAME_EMPTY`
* ###### `TOURNAMENT_NAME_DUPLICATE`
* ###### `TOURNAMENT_TYPE_EMPTY`
* ###### `PARTICIPANT_TYPE_EMPTY`
* ###### `TOURNAMENT_TYPE_NOT_SUPPORTED`
* ###### `TOURNAMENT_TYPE_UPDATE_FORBIDDEN`
* ###### `PARTICIPANT_TYPE_UPDATE_FORBIDDEN`
* ###### `BEGINNING_DATE_UPDATE_FORBIDDEN`
* ###### `TOURNAMENT_NOT_FOUND`
* ###### `CONTEST_NOT_FOUND`
* ###### `CONTEST_UPDATE_ATTRIBUTES_EMPTY`
* ###### `CONTEST_NOT_REACHED`
* ###### `CONTEST_SCORE_UPDATE_FORBIDDEN`
* ###### `CONTEST_FULL_TECH_DEFEAT_FORBIDDEN`
* ###### `GAME_LIMIT_EXCEEDED`
* ###### `SET_SCORE_EMPTY`
* ###### `PARTICIPANT_ONE_TECH_DEFEAT_EMPTY`
* ###### `PARTICIPANT_TWO_TECH_DEFEAT_EMPTY`
* ###### `PARTICIPANT_ONE_SCORE_EMPTY`
* ###### `PARTICIPANT_TWO_SCORE_EMPTY`
* ###### `PLAYER_FIRST_NAME_EMPTY`
* ###### `PLAYER_LAST_NAME_EMPTY`
* ###### `PLAYER_ONE_EMPTY`
* ###### `PLAYER_TWO_EMPTY`
* ###### `PLAYER_NOT_FOUND`
* ###### `TEAM_PLAYER_NOT_FOUND`
* ###### `TEAM_PLAYER_REDUNDANT`
* ###### `TEAM_NOT_FOUND`
* ###### `PARTICIPANT_NOT_FOUND`
* ###### `PLAYER_DUPLICATION`
* ###### `TEAM_DUPLICATION`
* ###### `TEAM_PLAYER_DUPLICATION`
* ###### `BIRTH_DATE_ILLEGAL`
* ###### `EXPERIENCE_YEAR_ILLEGAL`
* ###### `FORBIDDEN_PARTICIPANT_QUANTITY`
* ###### `FORBIDDEN_PARTICIPANT_QUANTITY_REMOVING`
* ###### `UNSUPPORTED_RESOURCE_TYPE`
* ###### `RESOURCE_OBJECT_EMPTY`
* ###### `RESOURCE_OBJECT_TYPE_FORBIDDEN`
* ###### `RESOURCE_OBJECT_ID_EMPTY`
* ###### `RESOURCE_OBJECT_ID_NOT_CORRESPOND_TO_REQUEST`
* ###### `RESOURCE_OBJECT_ATTRIBUTES_EMPTY`
* ###### `GENERAL_BAD_REQUEST`
* ###### `UNAUTHORIZED`
* ###### `AUTHENTICATION_FAILED`
* ###### `ACCOUNT_LOCKED`
* ###### `INTERNAL_SERVER_ERROR`