# Extra functionalities implemented

The project includes four additional features that go beyond the initial requirements:

---

## 1. Court management for tournament matches
**Implemented in:** Court administration menu  
**Interacting classes:** Courts, Matches, Tournaments  
**Files:**  
- `AdminController` → method `listCourts` with `@GetMapping("/courts")`  
- Views in `src/main/resources/templates/admin/courts`  
- `CourtRepository`, `CourtService`  

Courts were introduced as a **new element not originally required** but integrated into the system’s core logic.  
This feature adds realism to the project by allowing the simulation of tournament matches in specific courts, providing a more applied and practical context for a referee management application.

---

## 2. Administrator dashboard
**Implemented in:** Admin dashboard  
**Interacting classes:** User  
**Files:**  
- `AdminController` → method `@GetMapping("/dashboard")`  
- View in `src/main/resources/templates/admin/dashboard.html`  
- Uses `RefereeService`, `TournamentService`, `CourtService`, `MatchService`, `AssignmentsService`  

Although this was part of the recommended functionalities, the **admin dashboard is one of the project’s main features**.  
It acts as the **central hub** of the system, ensuring seamless interaction across all components and providing a unified environment for management.

---

## 3. Advanced filtering within managed entities
**Implemented in:** Administration menus of interacting entities  
**Interacting classes:** Referees, Tournaments, Courts, Matches  
**Files:** Implemented across the views of all managed entities  

One of the most important requirements for administrators is to **easily manage referees, tournaments, courts, and matches**.  
By incorporating **advanced filtering and search options**, administrators can handle large volumes of data more efficiently, making management faster and more intuitive.

---

## 4. Management of referee match assignments
**Implemented in:** Assignment management menu  
**Interacting classes:** Match assignments  
**Files:**  
- `MatchAssignment`  
- `MatchAssignmentRepository`  
- `MatchAssignmentService`  

Assignments include different states such as **accepted, canceled, or pending**.  
Typically, systems only wait for referees to complete their tasks before proceeding with financial operations. However, this feature enables the administrator to **intervene directly**, updating assignment states when necessary. This ensures better control of the tariff logic and provides flexibility in exceptional situations.
