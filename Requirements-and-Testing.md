# Personas to Features Mapping: 
## Alice (Casual User)
* Simple workout logging → Add Workout page with name, date, time
* Weekly/monthly summaries → Progress page stat cards showing this week and this month
* Visual consistency summary → Line graph on progress page showing cardio and weights over 8 weeks
* Delete incorrect workouts → Delete button on home page workout cards
* View past workouts → Home page workout history with search and sort filter

## Bob (Competitive Athlete)
* Multi-sport training programme → Programmes page with default plans including Triathlon Training Plan
* Log workouts across multiple sports → Add workout supports cardio (run, cycle, swim) and weights
* Track performance over time → Training readiness score on progress page based on last 4 weeks
* Competition tracking → Competitions page with personal bests and results
* Calendar view → Home page calendar showing workouts, competitions and programmes

## Cody (Beginner User)
* Suggested workout programmes → Default plans on programmes page
* Exercise instructions → Exercise guides page with images and descriptions for every muscle group
* FAQ support → Help page with accordion FAQ section
* Simple workout logging → Add workout page

## Mike (Advanced Lifter)
* Custom workout programmes → Custom plan builder on programmes page
* Track sets, reps and weight → Weights exercise logging with sets
* View strength progression → Progress page line graph

## Sprint Goal 7 (UI Personalisation)
* Dark/light mode toggle → Settings page with toggle that persists across all pages using localStorage

# How User Stories Evolved:
Initially our user stories focused on core functionality ie.logging workouts and viewing summaries. As development progressed, we identified additional needs from our personas. For example, Bob's need to know if he was ready for his triathlon led us to add the training readiness score in sprint 2, which was not in the original backlog. Similarly, Alice's need to quickly view progress without changing from the home page led us to integrate the donut charts and stat cards directly onto the home page. The live cardio tracker was added after identifying that Bob would benefit from real time tracking during runs rather than manual logging afterwards.

# Testing Strategy:
Our testing strategy was designed around the core user journeys identified through our personas.

| Test | Persona | User Story |
|------|---------|------------|
| `test_progress_page_contains_this_week` | Alice | View weekly summaries |
| `test_progress_page_contains_readiness` | Bob | Monitor training readiness |
| `test_home_page_contains_search_bar` | Alice | View past workouts |
| `test_home_page_contains_delete_button` | Alice/Bob | Delete incorrect workouts |
| `test_progress_page_contains_calories` | Alice | Simple activity monitoring |


# Acceptance Criteria Linked to Tests

### Sprint Goal 4 — Workout Logging & Summaries
| Acceptance Criteria | Test | Status |
|---------------------|------|--------|
| Log workout details (type, duration, etc.) | `test_add_workout_page_returns_200` | ✅ Pass |
| Save workouts to user account | `test_add_workout_post_redirects_if_empty_exercise_name` | ✅ Pass |
| View weekly/monthly summaries | `test_progress_page_contains_this_week` | ✅ Pass |
| View visual consistency summaries | `test_progress_page_contains_chart` | ✅ Pass |

### Sprint Goal 7 — UI Personalisation
| Acceptance Criteria | Test | Status |
|---------------------|------|--------|
| Users can toggle light/dark mode | `test_settings_page_returns_200` | ✅ Pass |
| Preference saved per user | `test_settings_page_contains_form` | ✅ Pass |
| UI updates globally across app | Manual testing across all pages | ✅ Pass |

### Sprint Goal 8 — Account & Session Management
| Acceptance Criteria | Test | Status |
|---------------------|------|--------|
| Users can log out securely | `test_home_redirects_if_not_logged` | ✅ Pass |
| Session is cleared properly | `test_progress_redirects_if_not_logged` | ✅ Pass |
| User redirected to login screen | `test_home_redirects_if_not_logged` | ✅ Pass |

### Sprint Goal 9 — User Preferences & Settings
| Acceptance Criteria | Test | Status |
|---------------------|------|--------|
| Users can change distance units | `test_settings_page_contains_form` | ✅ Pass |
| Settings persist per user | `test_settings_page_returns_200` | ✅ Pass |

### Sprint Goal 10 — Competition & Event Tracking
| Acceptance Criteria | Test | Status |
|---------------------|------|--------|
| Users can create competitions | `test_add_competition_accepts_standard_distance` | ✅ Pass |
| Users can set target dates | `test_add_competition_invalid_date_format_returns_error` | ✅ Pass |
| Progress tracked toward events | `test_progress_page_contains_readiness` | ✅ Pass |
