# **Solution Description: CABA Pro**

The CABA Basketball Association currently faces manual, decentralized, and error-prone management in referee coordination, game scheduling, and financial management. CABA Pro is a web application designed to transform this process, enabling centralized, efficient, and automated management of all activities related to referees and sporting events.

***

# **Actors**
**1. Administrator**

- Represents those responsible for logistics, scheduling, and finances within the Association.
- Has full access to all system functionalities.

**2. Referee**

- User with field or table Referee.
- Participates in games according to availability and ranking.
- Can accept or reject assignments and view their history and payments.

***

# How CABA Pro Solves Current Problems

## 1. Centralization of Referee Information (Personnel Management)

**Before:** Referee data scattered across spreadsheets, emails, or physical files.

**Now:** Administrators can create and edit referee profiles with:

- Personal information (name, contact, ID).
- Profile photo.
- Specialty (Field).
- Rank (FIBA, First Division, etc.).

**Benefit:** All information is organized and accessible on a single platform, with filters for quick search.

## 2. Match Scheduling Automation

**Before:** Assignments made manually, without traceability or availability control.

**Now:** The administrator creates matches, defines the location, time, and tournament.

- The system allows referees to be added in an orderly manner to each match.
- Specific roles (main referee, scorekeeper, etc.) are assigned in a clear and documented manner.

**Benefit:** Scheduling time is reduced, double assignment errors are avoided, and all matches are ensured to have the appropriate personnel.

## 3. Assignment Lifecycle Management

**Before:** Difficulty confirming referee attendance and communicating effectively.

**Now:** Referees receive automatic notifications of new assignments.

- They can accept or reject directly from the platform.
- The administrator views the status of each assignment in real time (pending, accepted, rejected).

**Benefit:** Direct communication, clear tracking, and less uncertainty about game coverage.

## 4. Simplification of Financial Management and Pre-Settlement

**Before:** Manual calculations prone to errors, with no transparency for referees.

**Now:** The system allows rates to be configured by rank and tournament.

- Automatic settlement reports are generated with participation history and corresponding amounts.
- Export of reports for accounting purposes.

**Benefit:** Increases transparency and trust, facilitates payment management, and significantly reduces human error.

***

# **Beneficios Clave de la Solución Propuesta**

| <!-- -->                  | <!-- -->                                                                |
|:-------------------------:|:-----------------------------------------------------------------------:|
| Área                      | Beneficio                                                               |
| Eficiencia                | Reducción del tiempo dedicado a tareas administrativas repetitivas.     |
| Reducción de Errores      | Menor dependencia de hojas de cálculo y control manual.                 |
| Transparencia             | Árbitros pueden consultar su historial y liquidaciones en todo momento. |
| Comunicación Centralizada | Un solo canal para notificaciones, confirmaciones y asignaciones.       |
| Escalabilidad             | Adaptable para nuevos torneos, árbitros y roles futuros.                |

# Contex Diagram
<img width="800" alt="Tarea3-Contexto drawio" src="https://github.com/user-attachments/assets/66f76a6c-84dd-4733-95bf-2c927907b565" >

# Containers diagram
<img width="800" alt="Tarea3-Contenedores drawio" src="https://github.com/user-attachments/assets/a1f44722-8435-4ae9-bc50-4c1d49c7dfcc" >

# Component diagram
<img width="800" alt="Tarea3-Componentes drawio" src="https://github.com/user-attachments/assets/8473284d-fa68-4a6b-8e87-260bcf9e0618" >

# Class diagram
<img width="800" alt="Tarea3-Clases drawio" src="https://github.com/user-attachments/assets/d8a9a23e-fc89-4c44-8e5b-107d812bbf60" >
