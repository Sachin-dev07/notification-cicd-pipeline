# Notification System Design

## Stage 1: REST API Design & Contract

### 1. Core Actions
The notification platform is designed to handle the lifecycle of user alerts, system updates, and personal messages. The core actions identified are:
- **Dispatch Notification**: Triggered by system events or admin actions to send a notification to a specific user or group.
- **Retrieve Notifications**: Fetch a paginated list of notifications for the logged-in user.
- **Mark as Read/Unread**: Update the status of a specific notification.
- **Mark All as Read**: Bulk update to clear all unread statuses.
- **Unread Count**: Quickly fetch the number of unread notifications for UI badges.
- **Delete Notification**: Remove a notification from the user's view.

### 2. REST API Endpoints

#### A. Send Notification (Internal/Admin)
*   **Endpoint**: `POST /api/v1/notifications`
*   **Description**: Dispatches a new notification to a user.
*   **Headers**:
    ```json
    {
      "Content-Type": "application/json",
      "x-api-key": "INTERNAL_SYSTEM_KEY"
    }
    ```
*   **Request Body**:
    ```json
    {
      "recipientId": "user_12345",
      "type": "ORDER_UPDATE",
      "priority": "HIGH",
      "title": "Order Shipped!",
      "message": "Your order #9987 has been dispatched and is on its way.",
      "metadata": {
        "orderId": "9987",
        "link": "/orders/9987"
      }
    }
    ```
*   **Response (201 Created)**:
    ```json
    {
      "success": true,
      "data": {
        "id": "notif_67890",
        "status": "SENT",
        "createdAt": "2024-05-14T12:00:00Z"
      }
    }
    ```

#### B. List Notifications (User)
*   **Endpoint**: `GET /api/v1/notifications?page=1&limit=20`
*   **Description**: Retrieves notifications for the authenticated user.
*   **Headers**:
    ```json
    {
      "Authorization": "Bearer <JWT_TOKEN>"
    }
    ```
*   **Response (200 OK)**:
    ```json
    {
      "success": true,
      "data": [
        {
          "id": "notif_67890",
          "title": "Order Shipped!",
          "message": "...",
          "isRead": false,
          "createdAt": "2024-05-14T12:00:00Z",
          "type": "ORDER_UPDATE"
        }
      ],
      "pagination": {
        "currentPage": 1,
        "totalPages": 5,
        "totalItems": 100
      }
    }
    ```

#### C. Mark as Read
*   **Endpoint**: `PATCH /api/v1/notifications/:id/read`
*   **Description**: Updates a notification's status to read.
*   **Response (200 OK)**:
    ```json
    {
      "success": true,
      "message": "Notification marked as read"
    }
    ```

#### D. Get Unread Count
*   **Endpoint**: `GET /api/v1/notifications/unread-count`
*   **Description**: Returns the count of unread notifications for the badge.
*   **Response (200 OK)**:
    ```json
    {
      "success": true,
      "unreadCount": 12
    }
    ```

### 3. Real-time Mechanism
To ensure users receive notifications instantly without refreshing, the system will utilize **WebSockets (Socket.io)**.

**Mechanism Flow:**
1.  **Connection**: When a user logs in, the React/Next.js frontend establishes a WebSocket connection with the Backend.
2.  **Authentication**: The socket connection is authenticated using the same JWT used for REST APIs.
3.  **Room Join**: Upon authentication, the user is joined to a private "room" based on their `userId`.
4.  **Event Emission**: When the `POST /api/v1/notifications` endpoint is called, the backend saves the notification to the DB and simultaneously emits a `new_notification` event to the user's specific room.
5.  **Frontend Handling**: The frontend listens for the `new_notification` event and updates the UI state (and shows a toast/alert) in real-time.

---

## Stage 2: Data Persistence & Scalability

### 1. Suggested Storage: MongoDB
For a notification system, **MongoDB (NoSQL)** is the recommended choice over traditional RDBMS.

**Rationale:**
-   **Schema Flexibility**: Notifications often carry varying metadata (e.g., an order update has an `orderId`, while a promo has a `discountCode`). MongoDB's document model handles this gracefully without complex joins or sparse columns.
-   **High Write Throughput**: Notification systems are write-heavy. MongoDB's performance in handling concurrent writes is superior for this use case.
-   **Scalability**: Built-in sharding allows the database to scale horizontally as the user base and notification volume grow.
-   **TTL Indexes**: MongoDB allows automatic deletion of old notifications (e.g., older than 30 days) using TTL (Time-To-Live) indexes, keeping the collection size manageable.

### 2. Database Schema (Mongoose-style)
```javascript
const NotificationSchema = new mongoose.Schema({
  recipientId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', index: true },
  type: { type: String, enum: ['INFO', 'ORDER_UPDATE', 'PROMO', 'SYSTEM'], required: true },
  priority: { type: String, enum: ['LOW', 'MEDIUM', 'HIGH'], default: 'LOW' },
  title: { type: String, required: true },
  message: { type: String, required: true },
  metadata: { type: Object }, // Flexible JSON for specific event data
  isRead: { type: Boolean, default: false, index: true },
  isDeleted: { type: Boolean, default: false },
  createdAt: { type: Date, default: Date.now, index: true }
});
```

### 3. Scalability Challenges & Solutions

| Problem | Solution |
| :--- | :--- |
| **Data Volume Increase** | Implement **Sharding** based on `recipientId` to distribute data across multiple servers. Use **TTL Indexes** to purge notifications older than 60 days. |
| **Query Performance** | Create **Compound Indexes** on `{ recipientId: 1, isRead: 1, createdAt: -1 }` to ensure the "Fetch Unread" and "List Latest" queries remain fast. |
| **High Unread Count Loads** | Use **Redis** to cache the unread count. Increment/Decrement the cache value on notification dispatch/read instead of hitting MongoDB every time the user navigates. |
| **Write Pressure** | Use a **Message Queue (RabbitMQ/Kafka)**. When a system event occurs, push it to a queue. A worker process then consumes the queue to write to DB and emit Socket events. |

### 4. Database Queries (NoSQL)

**A. Fetch Latest Notifications (Paginated)**
```javascript
db.notifications.find({ 
  recipientId: ObjectId("user_123"), 
  isDeleted: false 
})
.sort({ createdAt: -1 })
.skip(0)
.limit(20);
```

**B. Get Unread Count**
```javascript
db.notifications.countDocuments({ 
  recipientId: ObjectId("user_123"), 
  isRead: false, 
  isDeleted: false 
});
```

**C. Mark All as Read**
```javascript
db.notifications.updateMany(
  { recipientId: ObjectId("user_123"), isRead: false },
  { $set: { isRead: true } }
);
```

**D. Insert New Notification**
```javascript
db.notifications.insertOne({
  recipientId: ObjectId("user_123"),
  type: "SYSTEM",
  title: "Welcome!",
  message: "Thanks for joining our platform.",
  isRead: false,
  createdAt: new Date()
});
```

---

## Stage 3: Query Optimization & Indexing

### 1. Analysis of the Slow Query
**Original Query:**
```sql
SELECT * FROM notifications
WHERE studentID = 1042 AND isRead = false
ORDER BY createdAt ASC;
```

**Is it accurate?**
Yes, the query is logically accurate for fetching unread notifications for a specific student.

**Why is it slow?**
-   **Full Table Scan**: With 5,000,000 rows, if there is no index on `studentID`, the database must scan every single row.
-   **Inadequate Indexing**: If there is only an index on `studentID`, the DB still has to filter 5 million rows for `isRead = false` and then perform a **filesort** to order by `createdAt`.
-   **Select * Efficiency**: Fetching all columns (including potentially large text fields) increases I/O overhead.

### 2. Suggested Improvements
**Recommended Change:**
Create a **Composite Index** on `(studentID, isRead, createdAt)`.

**Why?**
-   The DB can immediately jump to the `studentID`.
-   It filters for `isRead = false` within that student's records using the index.
-   Since the index is already ordered by `createdAt`, it avoids an expensive sort operation.

**Computation Cost:**
-   **Before**: O(N) where N is the total number of notifications.
-   **After**: O(log N) for the search and O(K) to retrieve K notifications (where K << N). This is a massive performance gain.

### 3. Advice on Indexing Every Column
**Is this advice effective?**
**No**, adding an index on every column is a bad practice for several reasons:
-   **Write Performance**: Every `INSERT`, `UPDATE`, and `DELETE` operation becomes significantly slower because every index must be updated.
-   **Storage Overhead**: Indexes consume disk space and memory (Buffer Pool).
-   **Optimizer Confusion**: The query optimizer might choose a sub-optimal index if too many options are available.

### 4. Query for Placement Notifications (Last 7 Days)
```sql
SELECT * FROM notifications
WHERE notificationType = 'Placement'
AND createdAt >= NOW() - INTERVAL '7 days';
```

---

## Stage 4: Performance at Scale

### 1. The Problem
Fetching notifications on every page load for 50,000 students directly from the DB creates a bottleneck, especially during peak hours.

### 2. Suggested Solutions

| Strategy | Implementation | Trade-offs |
| :--- | :--- | :--- |
| **Caching (Redis)** | Store the unread count and latest 5 notifications in Redis for each student. | **Pros**: Sub-millisecond latency. **Cons**: Complexity in cache invalidation (must update cache on every new notification). |
| **Push Notifications (WebSockets)** | Use the mechanism from Stage 1. Only update the UI when a `new_notification` event is received. | **Pros**: Zero DB load for "polling". **Cons**: Server overhead for maintaining 50k concurrent socket connections. |
| **HTTP Caching / ETags** | Return `304 Not Modified` if the notifications haven't changed since the last fetch. | **Pros**: Saves bandwidth and some processing. **Cons**: Still requires a lightweight DB/Cache check to verify version. |

**Recommended Approach**: Combine **Redis Caching** (for counts) with **WebSockets** (for real-time updates). Only hit the primary DB when the user explicitly clicks "View All Notifications".

---

## Stage 5: Reliable Mass Notifications

### 1. Shortcomings of the Current Implementation
The current loop is **Synchronous** and **Fragile**:
-   **Performance**: 50,000 sequential API/DB calls will take minutes, potentially timing out the request.
-   **Reliability**: If student #201 fails, the remaining 49,800 students might never get notified. There is no retry logic.
-   **Atomicity**: The process of saving to DB and sending email are tied together; one failure shouldn't necessarily block the other.

### 2. Redesign: Background Job Queues
The process should be **Asynchronous** and **Decoupled**.

**Revised Strategy:**
1.  **Producer**: The `notify_all` function only pushes a "task" to a Message Queue (e.g., RabbitMQ, BullMQ).
2.  **Consumer**: Multiple worker processes pick up these tasks and execute them in parallel.
3.  **Idempotency**: Use a unique `id` for each notification to ensure that if a worker retries, the student doesn't get the same email twice.

### 3. Revised Pseudocode
```javascript
// Producer: Fast, returns immediately
async function notify_all(student_ids, message) {
  // Push to a distributed queue in batches
  await notificationQueue.addBulk(student_ids.map(id => ({
    data: { student_id: id, message, retryCount: 0 }
  })));
}

// Consumer/Worker: Processes in background
worker.process(async (job) => {
  const { student_id, message } = job.data;
  
  try {
    // These should happen in parallel or as sub-tasks
    await Promise.all([
      save_to_db(student_id, message),
      send_email(student_id, message),
      push_to_app(student_id, message)
    ]);
  } catch (error) {
    // Queue handles automatic retries with exponential backoff
    throw new Error(`Failed to notify ${student_id}`);
  }
});
```

---

## Stage 6: Priority Inbox Implementation

### 1. Approach
To determine the "Top N" notifications, we calculate a **Priority Score** for each notification:
-   **Weight**: Placement (3) > Result (2) > Event (1).
-   **Recency**: Notifications are weighted by their timestamp.
-   **Formula**: `Score = (Weight * Constant) + UnixTimestamp`.

### 2. Implementation (TypeScript)
I have implemented a standalone script `priority_inbox.ts` that fetches from the provided API and identifies the top 10 notifications based on the rules.

### 3. Maintaining Top 10 Efficiently
As new notifications arrive:
-   **Min-Heap**: Use a Min-Heap of size 10. When a new notification arrives, calculate its score. If it's higher than the heap's minimum, replace the minimum and re-heapify. Complexity: O(log 10).
-   **In-Memory Cache**: Keep the top 10 in a Redis Sorted Set (ZSET) per user.

