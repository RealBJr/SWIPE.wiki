# Class Diagram

```mermaid
classDiagram

class User {
  +userId: string
  +email: string
  -passwordHash: string
  +isVerified: boolean
  +register(email string, password string): boolean
  +authenticate(password string): boolean
  +swipeRight(targetUserId string): void
  +connectWith(targetId string): Connection
  +startChat(connectionId string): Chat
}

class Profile {
  +profileId: string
  +displayName: string
  +bio: string
  +savedCourses: string[]
  +viewProfessorReviews(): Review[]
  +viewClassReviews(): Review[]
  +viewTaReviews(): Review[]
}

class Account {
  +accountId: string
  +provider: string
  +lastLogin: Date
  +linkExternal(provider string, token string): boolean
  +logout(): void
}

class Connection {
  +connectionId: string
  +userAId: string
  +userBId: string
  +isMutual: boolean
  +accept(): void
  +reject(): void
}

class MatchSwipe {
  +swipeId: string
  +initiatorId: string
  +targetId: string
  +direction: string
  +performSwipe(direction string): boolean
}

class Chat {
  +chatId: string
  +participantIds: string[]
  +sendMessage(senderId string, text string): Message
  +fetchHistory(): Message[]
}

class Message {
  +messageId: string
  +senderId: string
  +content: string
  +sentAt: Date
}

class Review {
  +reviewId: string
  +authorId: string
  +targetId: string
  +rating: int
  +comment: string
  +submit(): boolean
}

class Course {
  +courseId: string
  +title: string
  +department: string
  +addReview(r Review): void
  +getReviews(): Review[]
}

class Person {
  +personId: string
  +name: string
  +email: string
}

class Professor {
  +professorId: string
  +department: string
  +getProfessorReviews(): Review[]
}

class TA {
  +taId: string
  +courseAssignedId: string
  +getTaReviews(): Review[]
}

class AuthenticationService {
  +validateCredentials(email string, password string): boolean
  +issueToken(accountId string): string
}

Person <|-- User
Person <|-- Professor
Person <|-- TA
User *-- Profile : contains
User o-- Account : has-account
User --> MatchSwipe : performs
MatchSwipe --> Connection : creates
User --> Connection : initiates
Connection --> Chat : opens
Chat *-- Message : contains
Course o-- Review : collects
Review --> User : authoredBy
Review --> Course : aboutCourse
Review --> Professor : aboutProfessor
Review --> TA : aboutTA
Professor --> Course : teaches
TA --> Course : assists
AuthenticationService --> Account : verifies
AuthenticationService --> User : authenticates
```