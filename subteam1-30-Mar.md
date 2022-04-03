## Feature 2 - Announcement

### Tasks:
- Modal - Hajin
- Announcement Card - Jimmy
- Dashboard announcement - Jiaru
- Announcement page - Raina
- GET Announcements/ - Adam
- Add Model
- POST Announcements/ - Syon
- Add “latestAnnouncement” field to House schema

### Mockup:
- https://www.figma.com/file/p0wFmGgSawMEw7czqCQeeP/Flatshare?node-id=0%3A1
 
### Announcement Schema:
- Date
- House code
- Title
- Description

### Endpoints

#### POST Announcements/:
- House code
- Title
Description
=> latest announcement will replace the latestAnnouncement field of the house

#### GET /announcements/:houseCode
- [ {houseCode, title, description } ]
