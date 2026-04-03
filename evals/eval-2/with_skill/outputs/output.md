# Project Task Distribution

## 1. Role Definitions
The project requires building an internal dashboard with real-time graphs and Google OAuth for authentication. To ensure an exactly equal workload for only two developers, we will split the responsibilities into two Full-Stack roles, carefully balancing the frontend data visualization with backend real-time architecture and auth.

- **Developer 1 (Focus: Auth & Data Pipeline)**: Handles authentication, database modeling, and backend real-time data streaming.
- **Developer 2 (Focus: UI & Visualization)**: Handles the frontend shell, integration of real-time graphs, and deployment.

## 2. Master Task List

| Task | Complexity | Time Exp. |
| --- | --- | --- |
| T1: Repository Init & CI/CD Setup | 2 | 4h |
| T2: Google OAuth Backend Integration | 5 | 10h |
| T3: Google OAuth Frontend Integration | 3 | 6h |
| T4: Database Schema for Dashboard Data | 3 | 6h |
| T5: WebSocket/Real-time Backend Setup | 8 | 16h |
| T6: Frontend Dashboard Layout & Routing | 3 | 8h |
| T7: Real-time Graph Components (Frontend) | 8 | 16h |
| T8: State Management for Live Data | 5 | 10h |
| T9: Internal API Endpoints (CRUD) | 3 | 8h |
| T10: End-to-End Testing & QA | 4 | 8h |

## 3. Equitable Distribution

### Developer 1 (Focus: Auth & Data Pipeline)
- **Tasks:**
  - T2: Google OAuth Backend Integration (Complexity: 5, Time: 10h)
  - T4: Database Schema for Dashboard Data (Complexity: 3, Time: 6h)
  - T5: WebSocket/Real-time Backend Setup (Complexity: 8, Time: 16h)
  - T9: Internal API Endpoints (CRUD) (Complexity: 3, Time: 8h)
  - T10: End-to-End Testing & QA (Complexity: 3, Time: 6h) *(Split task)*
- **Totals:**
  - Tasks: 5
  - Complexity Points: 22
  - Estimated Time: 46h

### Developer 2 (Focus: UI & Visualization)
- **Tasks:**
  - T1: Repository Init & CI/CD Setup (Complexity: 2, Time: 4h)
  - T3: Google OAuth Frontend Integration (Complexity: 3, Time: 6h)
  - T6: Frontend Dashboard Layout & Routing (Complexity: 3, Time: 8h)
  - T7: Real-time Graph Components (Frontend) (Complexity: 8, Time: 16h)
  - T8: State Management for Live Data (Complexity: 5, Time: 10h)
  - T10: End-to-End Testing & QA (Complexity: 1, Time: 2h) *(Split task)*
- **Totals:**
  - Tasks: 6
  - Complexity Points: 22
  - Estimated Time: 46h

## 4. Variance Check

| Metric | Developer 1 | Developer 2 | Variance |
| --- | --- | --- | --- |
| Total Tasks | 5 | 6 | +1 (Dev 2) |
| Total Complexity | 22 | 22 | 0 |
| Total Time (h) | 46h | 46h | 0 |

The distribution of complexity points and estimated time is perfectly balanced at 22 points and 46 hours each. Developer 2 takes on one extra minor task to ensure the time/complexity math aligns perfectly.