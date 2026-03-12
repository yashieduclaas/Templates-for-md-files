Point about how will we how will people know about the MD files? And I'm thinking we can create a single source of truth while creating MD file. We can also like we can maintain excel excel sheet or we can create a normal normal documentation which will create the which will have the links to MD file. But we should set a standard that whatever file a developer need, it should pull from git. The developer should pull that file from git, but the name and the name of the branch or the name of the file that should be taken from google sheet. And for non technical people to reference the Maryland file we can upload our Maryland files and links to our Maryland file. So. OK. Yes. OK, OK, OK. I like. I'll add this point inside the setup framework. Yes, yes, OK. So I think so the pre development framework is pretty clear like how we are supposed to before writing a single line of code what what we are supposed to do. Now let's move on to the core framework. Core framework is all about doing feature based development. And when I say feature based development I mean how how a developer will generate prompt, how a developer will use GitHub Co pilot everything. OK so this is the Co development framework document and like I'll explain the strategy over here. Chair GPT has inside char GPT. We have created a project OK and that project has reference to all of the MD file present inside the current code base. And I need to work on module management feature right now. So what I can do is my task was create module management UI screen. This task this is a, this is a. This is a main task. This task will be divided into sub task by chat GPT. Like salil search said we need micro prompts. Well do not over do not overwhelm anything like break it down into small small stuff and then create prompt for that. So every task will be. Like will be jot down into a small list of tasks and and chat GPT will create. Will create the prompts for sub task first OK. So the developer has to manually copy paste the prompt from chat GPT to copilot and give reference to the Maryland files required which will also be provided by chat GPT and how the development process will work is after VSO. After our Co pilot has finished coding the developer needs to verify if if. If the if BS code has coded correctly or not. If it is I have also added a rule inside a rule file. The rule file the rulemd file which says that some some file you get a copilot. Pro cannot edit some files because they are because they are data sensitive. So these these types of rule we have also added and like we like I'll update the VS code, copilot pro documentation and MD files. So I'll share that with with everyone, so everyone is aware what kind of MD files do we need to add. So right now like the project uses a flat within layer source of truth that front end is different, back end is different and the shared stuff is different. So this is a like this is the proper code base which will be proper repository structure which will be followed by Github Co Pilot Pro, even the naming convention. What naming convention do we use over here in development that will also be given to Github Co Pilot Pro as as an Maryland file rule inside the Maryland files? But whether the code works or not, do we need to keep the code or not? This is solely the responsibility of the developer. The developer should never blindly click on keep all or under all. The developer should verify which files has been edited. Like if I am working on module management like it shouldn't edit any other screen right? It should edit module management. So these things the manual intervention is needed at every point. And after the developer has verified OK that this is working, we can proceed. So like they can ask their senior to OK you can. I have pushed all of the code inside the branch. You can you can merge into them into the main branch. So this is how the cycle will be. We will take the prompt from chat GPT. We will paste that prompt inside GitHub Co. pilot. And if Maryland files are updated we need to manually we need to manually update Maryland files inside the chat GPT. Create like we are not sure about creating a custom node or not right now but inside a inside the project feature we can we can do that. We can like keep updating our MD file. The only the only crucial thing is Github copilot pro and chat GPT should always be on the link and working with the same Maryland files and developer needs to verify it if a Maryland file has been updated. The whole team should pull it and updated in charge GP2. OK so like, do you have any questions? OK so after after we have approved that yes this we are going to keep this code. There will be test generated using. Github Co pilot pro, Github Co pilot will generate will generate test to check whether whether the feature the developer the all the files changed are matching are matching the description of our feature or not. If more if a add button should be able, when we click on the add button it should be able to it should take us to a form OK. So from there we can add different modules. But if if the user doesn't have permission this is 2 test cases which I'm giving example of if it is not a global user, if the user does not have does not have like permission to create new module when when the person clicks on add module it shouldn't work. So this is a simple test case. So all of these test cases will be generated using an Maryland file by Github Co Pilot Pro itself. And after creating a particular feature Github copilot will will after generating a test case, it will test our like efficiency of a code with that. Is this thing passing the test cases or not? And if it is not like it will implement the code until the test case pass. OK like I told you about the self verification low that after developer provides a prompt and Co pilot chat starts coding it will it it will check simultaneously like if if it follows, if it follows our coding standards or not and if it like if it has finished coding and. Like, I'm talking about the Granule level OK right now. If it has finished coding but like at end of the at end of every prompt it should like it should be mentioned that the coding standard should be followed. It will check if the coding standard is followed or not. If it is not followed it will like implement. It will start the implementation from the beginning till we get the output that we require. So there are multiple type checks over here. So this is the architecture boundary in force. OK. OK OK. OK. OK. OK. OK. Yes, yes, I understand. I understand. OK. OK. OK so like I. OK, so I'll just finish the post post development documentation. And this is the operation phase, operations phase of our whole pipeline. So after features are being built and merged, now the system like it should be redeployed or like it goes into continuous development. If any bug is there we work on it so. Everything like maintenance, security, scanning, bugs, cicdeployment. Everything related to that will be inside the post development post development framework and it works in the same way as our core does. It is just separated because this is done after we finish our coating. So like we finish our basic development it goes into continuous development. That is the only reason this document is like is this document is separate from core development. And like there is the there is one important part suppose like we we have a review meeting how Github Co pilot Pro is performing OK and I have some points that I tried doing this but Github Co pilot pro was it was not working properly. So we can identify the pain points or that what are the pain points? How we need to train our developers? How we need to train our git of Co pilot pro or do we need to add? A new MD file so that pain point you know the problem can be solved. So this is the guest of this document, the post development document. How we will fix bugs? How breaking like everything we do after the after the basic coding part is done is compromised inside the? Post development framework. OK so like do you have any questions or any suggestions so I can add into the documentations? A what? OK, OK, OK. Let me open the document again. OK. So we keep the track of component like it's actually pretty well defined over here, like what doesn't work, oregon what does if a component needs a whole revamp or like something keeps breaking again and again so that will be present inside a semantic version. OK. OK. OK. So I have noted all of the points that you have suggested. Links to MD file and like a document where everything is maintained and cutting down the theory part to to a shorter version. OK. OK OK. OK OK. OK so like do I need to edit this document and cut them down or? OK. OK. KCS. Yes. Yes, OK. OK. OK so like what I can do right now is I'll keep the setup document as it is because that will like that can be explained inside the pre document, pre framework. So I'll create three new documents which will have a shortened summary. Uh like I think so uh, 5 to 6 pages is. Uh like, is it a pro? Like 5 to 6 pages? Right now I think so the documents are almost 25. The documents are almost 25 pages 2534. So these these will be the the like main documentation. But if someone wants to learn more they can refer to this before starting the development. They can refer to this but for like getting a short summary of how everything is working. What is our plan? I can create three short documentations for this. Yeah. OK like I have noted down business stakeholder, late developers and. OK. Thank you, Sir. Yes. Or should I share these documentation with Sir Salil via mail or? OK. Yes, OK. Actually the like the documentation explanation part is done right now. I'll move on to creating three short documentation for the meeting. So. Yes, thank you. Hey, Cortana. # Database Schema

> **Document type**: Database Reference
> **Database**: PostgreSQL 15
> **ORM**: Prisma 5
> **Schema file**: `prisma/schema.prisma`
> **Consumed by**: GitHub Copilot, ChatGPT Controller, Backend Developers, DBA

---

## Entity Relationship Overview

```
users ──────────────────────────────────────────┐
  │                                              │
  │  (createdById)                               │
  ▼                                              │
tickets ──── (agentId) ──── agents              │
  │                                              │
  └─────────────────────────────────────────────┘
                                         (all entities have createdById → users)
```

---

## Prisma Schema

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─────────────────────────────────────────
// ENUMS
// ─────────────────────────────────────────

enum TicketPriority {
  LOW
  MEDIUM
  HIGH
  CRITICAL
}

enum TicketStatus {
  OPEN
  IN_PROGRESS
  RESOLVED
  CLOSED
}

// ─────────────────────────────────────────
// MODELS
// ─────────────────────────────────────────

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String
  isActive  Boolean  @default(true)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  tickets   Ticket[] @relation("CreatedByUser")

  @@map("users")
}

model Agent {
  id        String   @id @default(uuid())
  name      String
  email     String   @unique
  isActive  Boolean  @default(true)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  tickets   Ticket[] @relation("AssignedAgent")

  @@map("agents")
}

model Ticket {
  id          String         @id @default(uuid())
  title       String         @db.VarChar(255)
  description String?        @db.Text
  priority    TicketPriority @default(MEDIUM)
  status      TicketStatus   @default(OPEN)
  category    String         @db.VarChar(100)

  agentId     String?
  agent       Agent?         @relation("AssignedAgent", fields: [agentId], references: [id])

  createdById String
  createdBy   User           @relation("CreatedByUser", fields: [createdById], references: [id])

  createdAt   DateTime       @default(now())
  updatedAt   DateTime       @updatedAt

  @@index([status])
  @@index([priority])
  @@index([agentId])
  @@index([createdById])
  @@index([createdAt])

  @@map("tickets")
}
```

---

## Entity Descriptions

### `users`

Represents authenticated system users (support agents, admins, reporters).

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `UUID` | PK, not null | Auto-generated |
| `email` | `VARCHAR` | Unique, not null | Login identifier |
| `name` | `VARCHAR` | Not null | Display name |
| `isActive` | `BOOLEAN` | Not null, default `true` | Soft-disable flag |
| `createdAt` | `TIMESTAMPTZ` | Not null | Auto-set on insert |
| `updatedAt` | `TIMESTAMPTZ` | Not null | Auto-updated |

---

### `agents`

Represents support agents that tickets can be assigned to.
Agents may or may not be `users` (agents can be external or system-managed).

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `UUID` | PK, not null | Auto-generated |
| `name` | `VARCHAR` | Not null | Display name |
| `email` | `VARCHAR` | Unique, not null | Contact email |
| `isActive` | `BOOLEAN` | Not null, default `true` | Only active agents can be assigned tickets |
| `createdAt` | `TIMESTAMPTZ` | Not null | Auto-set on insert |
| `updatedAt` | `TIMESTAMPTZ` | Not null | Auto-updated |

---

### `tickets`

Core entity. Represents a support request from creation through resolution.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `UUID` | PK, not null | Auto-generated |
| `title` | `VARCHAR(255)` | Not null | Required, max 255 chars |
| `description` | `TEXT` | Nullable | Optional, max 5000 chars (app-level) |
| `priority` | `ENUM` | Not null, default `MEDIUM` | `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| `status` | `ENUM` | Not null, default `OPEN` | `OPEN`, `IN_PROGRESS`, `RESOLVED`, `CLOSED` |
| `category` | `VARCHAR(100)` | Not null | e.g., `BUG`, `BILLING`, `FEATURE_REQUEST` |
| `agentId` | `UUID` | FK → `agents.id`, nullable | Assigned agent; null = unassigned |
| `createdById` | `UUID` | FK → `users.id`, not null | Set from JWT, not user input |
| `createdAt` | `TIMESTAMPTZ` | Not null | Auto-set on insert |
| `updatedAt` | `TIMESTAMPTZ` | Not null | Auto-updated |

**Indexes**:
- `status` — for queue filtering
- `priority` — for priority filtering
- `agentId` — for agent workload queries
- `createdById` — for user history queries
- `createdAt` — for time-range queries

---

## Migration Rules

1. Migration files are generated via `pnpm db:migrate:dev --name <migration-name>`.
2. Never edit a migration file after it has been applied to any environment.
3. All schema changes must go through a new migration.
4. Destructive changes (DROP COLUMN, DROP TABLE) require a separate migration and approval.
5. All migrations must be reviewed before merging to `main`.

---

## Seed Data

Development seed file: `prisma/seed.ts`

```bash
# Reset and reseed local database
pnpm db:reset

# Seed only (database must already have schema)
pnpm db:seed
```

Seed creates:
- 5 `User` records
- 10 `Agent` records
- 50 `Ticket` records with varied statuses and priorities
