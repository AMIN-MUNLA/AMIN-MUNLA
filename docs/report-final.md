# DA219B Fullstack Lab Report
**Student:** Mhd Amin Munla  
**Project:** Senior Companion Check-In Planner  
**Course:** DA219B

## System Overview
This app is for family members, volunteers, and caregivers who check in on older adults.  
It gives one place to log each check-in and see basic wellbeing information after the visit.  
The frontend is React (Vite), and the backend is Node.js/Express with MongoDB Atlas.  
The main collection is `CheckInVisit`, and it connects to `Senior` and `Companion`.  
Users can create, read, update, and delete visits from one simple dashboard.  
The UI also supports search by senior name and filter by visit type.  
The system is built to stay easy to run, easy to explain, and easy to test in seminar.

## Database Design
The database has three collections:
- `Senior`: older adult profile (`fullName`, `age`, `city`, `contactPhone`, `supportLevel`)
- `Companion`: person doing check-in (`fullName`, `relationshipType`, `phone`, `preferredLanguage`)
- `CheckInVisit`: visit record (`seniorId`, `companionId`, `checkInDate`, `visitType`, `moodAfterVisit`, `medicationTaken`, `notes`)

Relationships use ObjectId references:
- `CheckInVisit.seniorId` -> `Senior._id`
- `CheckInVisit.companionId` -> `Companion._id`

This means:
- one Senior can have many CheckInVisit records
- one Companion can have many CheckInVisit records

```mermaid
erDiagram
    SENIORS ||--o{ CHECK_IN_VISITS : receives
    COMPANIONS ||--o{ CHECK_IN_VISITS : performs

    SENIORS {
      objectId _id
      string fullName
      number age
      string city
      string contactPhone
      string supportLevel
    }

    COMPANIONS {
      objectId _id
      string fullName
      string relationshipType
      string phone
      string preferredLanguage
    }

    CHECK_IN_VISITS {
      objectId _id
      objectId seniorId
      objectId companionId
      date checkInDate
      string visitType
      number moodAfterVisit
      boolean medicationTaken
      string notes
    }
```

Figure 1: Data model diagram showing the relationship between seniors, companions, and check-in visits.

## Two API Endpoints
### Endpoint 1
- Route: `/api/check-in-visits`
- Method: `POST`
- Expected request body:

```json
{
  "seniorId": "680d5ed2875f68d7d4c12345",
  "companionId": "680d5ed2875f68d7d4c67890",
  "checkInDate": "2026-04-24T10:30:00.000Z",
  "visitType": "home_visit",
  "moodAfterVisit": 4,
  "medicationTaken": true,
  "notes": "Walked for 20 minutes and checked medication box."
}
```

- Example response:

```json
{
  "_id": "680d611b875f68d7d4c9ab01",
  "visitType": "home_visit",
  "moodAfterVisit": 4,
  "medicationTaken": true
}
```

### Endpoint 2
- Route: `/api/check-in-visits/:id`
- Method: `PUT`
- Expected request body:

```json
{
  "visitType": "video_call",
  "moodAfterVisit": 5,
  "medicationTaken": true,
  "notes": "Follow-up call, mood improved after family support."
}
```

- Example response:

```json
{
  "_id": "680d611b875f68d7d4c9ab01",
  "visitType": "video_call",
  "moodAfterVisit": 5,
  "medicationTaken": true
}
```

## Reflection
One challenge was database setup during final testing.  
The app could start, but data endpoints failed when `MONGODB_URI` was missing or still placeholder text.  
I solved this by adding clearer checks and error messages for DB configuration and seeding.  
What I learned is that good error messages save time and make live presentation much easier.

## Feature Iteration
One feature I changed during development was MongoDB URI validation and seed reliability.

- Commit `72dc23e`: first step, placeholder URI values were treated as not configured.
- Commit `a646bde`: second step, seed script error message was improved to clearly tell what to fix.

I changed this feature because it was causing confusion during startup and seminar preparation.

## What I Would Do Differently
If I had more time, I would add simple frontend tests for the main CRUD flow and filter flow.  
I would also add basic role-based login (family/volunteer) as a next step.

## Extra Libraries/Frameworks
- Backend: `express`, `mongoose`, `cors`, `dotenv`
- Frontend: `react`, `react-dom`, `vite`
- Dev tools: `eslint`, `nodemon` (optional)
