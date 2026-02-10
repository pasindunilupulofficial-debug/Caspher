# Project: Caspher Networks - Documentation & Instructions

## 1. Project Overview
**Caspher Networks** is a feature-rich social media web application designed for seamless interaction, media sharing, and real-time-like local data management. The app features a vibrant Red-Yellow gradient theme and a user interface inspired by modern social platforms like Facebook.

---

## 2. Business Requirements (Functional)

### A. User Authentication
* **Registration:** New users must be able to create an account with a username, email, and password.
* **Login:** Secure entry for returning users.
* **Session Management:** Maintain user state once logged in.

### B. Core Social Features
* **Global Feed:** A central place to view posts from all users.
* **Media Sharing:** Ability to upload and display photos and videos.
* **Engagement:** * **Likes/Votes:** Users can react to media content.
    * **Commenting:** Threaded or simple text replies to posts.

### C. Communication
* **Chat System:** A dedicated interface for private messaging between users.

### D. User Profile
* **Profile Management:** A "Facebook-style" settings area to update profile pictures, bios, and personal details.
* **Personal Wall:** View only the posts created by the specific user.

---

## 3. Technical Requirements (Tech Stack)

| Component | Technology |
| :--- | :--- |
| **Structure** | HTML5 |
| **Styling** | Tailwind CSS (CDN or CLI) |
| **Logic** | Vanilla JavaScript (ES6+) |
| **Local Database** | Dexie.js (Wrapper for IndexedDB) |
| **Theme** | Gradient: `from-red-600 to-yellow-500` |

---

## 4. Database Schema (Dexie.js)

To store data locally in the browser, define the following stores in your `db.js`:

```javascript
const db = new Dexie("CaspherDB");
db.version(1).stores({
  users: "++id, username, email, password, profilePic, bio",
  posts: "++id, userId, content, media, mediaType, likes, comments, timestamp",
  messages: "++id, senderId, receiverId, text, timestamp"
});