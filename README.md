| 항목 | 내용 |
| --- | --- |
| 분석 목표 | MLB 스탯(Bat_Speed, Avg_EV, Avg LA (°))으로 홈런 타자(20개 미만 = 0, 이상 = 1)인지 맞힌다. |
| 데이터 | MLB 공식 사이트 → 318명 추출 |
| 정답 (y) | 홈런 20개 이상 → 1 |
| 분석 방법 | 딥러닝 (Keras Sequential, Dense 16 → 8 → 1) |
| 평가 지표 | 정확도 |

| 학습 개수 / 시험 개수 | 254 / 64 |
| --- | --- |

자료 출처 : https://baseballsavant.mlb.com/leaderboard/custom?year=2026&type=batter&filter=&min=250&selections=player_age%2Cab%2Cpa%2Chome_run%2Cavg_swing_speed%2Cexit_velocity_avg%2Claunch_angle_avg%2Csweet_spot_percent&chart=false&x=ab&y=ab&r=no&chartType=beeswarm&sort=sweet_spot_percent&sortDir=desc
