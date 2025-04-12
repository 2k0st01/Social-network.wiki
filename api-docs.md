### [⬅️ Back to Home](Home)
---
# 📘 API Documentation

Below is the detailed list of available endpoints for each microservice.

---

## 🔐 authentication-client

Handles registration, login, token validation, email verification, and password management.

---

### `POST /api/registration`

**Description:** Register a new user  
**Authentication required:** ❌ No

**Request Body:**
```json
{
  "email": "example@mail.com",
  "username": "john_doe",
  "password": "Password123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Registration successful"
}
```

---

### `POST /api/login`

**Description:** Log in with credentials and receive a JWT  
**Authentication required:** ❌ No

**Request Body:**
```json
{
  "email": "example@mail.com",
  "password": "Password123"
}
```

**Response:**
```json
{
  "message": "Success",
  "token": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI...",
  "userId": 1,
  "email": "example@mail.com"
}
```

---

### `POST /api/validateToken`

**Description:** Validate JWT token and return user info  
**Authentication required:** ✅ Yes (in `Authorization` header)

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "id": 1,
  "username": "john_doe",
  "email": "example@mail.com"
}
```

---

### `POST /api/recoverPassword`

**Description:** Start password recovery process  
**Authentication required:** ❌ No

**Request Body:**
```json
{
  "email": "example@mail.com"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Email was sent"
}
```

---

### `POST /api/changePassword?token={token}`

**Description:** Complete password reset via recovery token  
**Authentication required:** ❌ No

**Request Param:** `token` (in URL)  
**Request Body:**
```json
{
  "newPassword": "NewPassword123",
  "repeatNewPassword": "NewPassword123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Password was changed"
}
```

---

### `POST /date/changePassword`

**Description:** Change password for logged-in user  
**Authentication required:** ✅ Yes

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "lastPassword": "OldPassword123",
  "newPassword": "NewPassword123",
  "repeatNewPassword": "NewPassword123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Password was changed"
}
```

---

### `POST /api/verificationEmail`

**Description:** Request email confirmation  
**Authentication required:** ❌ No

**Request Body:**
```json
{
  "email": "example@mail.com"
}
```

---

### `POST /api/confirm?token={token}`

**Description:** Confirm email via token  
**Authentication required:** ❌ No  
**Request Param:** `token`

**Response:** `String` message about result

---

### `POST /api/getUserNames`

**Description:** Get map of user IDs to usernames  
**Authentication required:** ✅ Yes

**Request Body:**
```json
[1, 2, 3]
```

**Response:**
```json
{
  "1": "userA",
  "2": "userB",
  "3": "userC"
}
```

---

### `GET /api/checkUserExist/{userId}`

**Description:** Check if user with given ID exists  
**Authentication required:** ❌ No

**Response:** `true` / `false`

---

### `GET /api/getUsersNames?firstId=X&secondId=Y`

**Description:** Get usernames of two users by ID  
**Authentication required:** ❌ No

**Response:**
```json
["user1", "user2"]
```

---

### `GET /scan/users?username=searchTerm`

**Description:** Search users by username  
**Authentication required:** ✅ Yes

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
[
  {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com"
  }
]
```

---

### `POST /scan/getUserName`

**Description:** Get user info by ID  
**Request Body:**
```json
{
  "id": 1
}
```

**Response:**
```json
{
  "id": 1,
  "username": "john_doe",
  "email": "john@example.com"
}
```

---

---

## 💬 eureka-client-messenger

Manages private messaging (Directs) between users.

All endpoints require **JWT token** and custom user headers.

---

### 🔐 Required Headers for all endpoints:

```
Authorization: Bearer <token>
X-User-Id: <userId>
X-User-Name: <username>
X-User-Email: <email>
```

---

### `POST /apis/createDirect`

**Description:** Create or reuse a Direct (chat) between two users

**Request Param:**
```
secondUserName=targetUsername
```

**Response:** `true` or `false`  
Returns `true` if the direct chat was created or already exists.

---

### `GET /apis/direct?page=X`

**Description:** Get list of all Directs for the current user (with pagination)

**Request Param:**
```
page=0
```

**Response:**
```json
[
  {
    "id": "directId123",
    "username": "friend_name"
  }
]
```

---

### `POST /apis/send`

**Description:** Send a message in a direct chat

**Request Body:**
```json
{
  "toUserId": "2",
  "message": "Hello, how are you?"
}
```

**Response:** `true` if message was sent

---

### `GET /apis/getMessages/{id}?page=X`

**Description:** Get messages for a given direct chat ID (with pagination)

**Path Variable:**
```
{id} = direct ID
```

**Request Param:**
```
page=0
```

**Response:**
```json
[
  {
    "userName": "user1",
    "user": 1,
    "message": "Hey!",
    "time": "2025-04-12T14:32:00"
  },
  ...
]
```

---

## 🖼️ eureka-file-store

Handles media file uploads and interactions with AWS S3.

**All endpoints require:**
```
Authorization: Bearer <token>  
X-User-Id, X-User-Name, X-User-Email
```

---

### `POST /files/upload`

**Description:** Upload one or more post images.

**Form Data:**
```
file=[MultipartFile, MultipartFile, ...]
```

**Response:**
```json
[
  "https://s3.amazonaws.com/bucket/image1.jpg",
  "https://s3.amazonaws.com/bucket/image2.jpg"
]
```

---

### `POST /files/uploadTemp`

**Description:** Same as `/upload`, used for temporary uploads.

---

### `POST /files/uploadUserPic`

**Description:** Upload a user avatar.

**Form Data:**
```
file=MultipartFile
```

**Response:**
```json
"https://s3.amazonaws.com/bucket/avatar.jpg"
```

---

### `GET /files/api/photos/{id}`

**Description:** Get list of photo URLs for user ID.

**Response:**
```json
[
  "https://s3.amazonaws.com/bucket/image1.jpg",
  "https://s3.amazonaws.com/bucket/image2.jpg"
]
```

---

### `GET /files/api/photos`

**Description:** Get list of current user’s photo URLs.

**Response:** Same as above

---

## 📝 post-service

Manages posts, likes, comments, avatars, and post-related metadata.

**All endpoints require:**
```
Authorization: Bearer <token>  
X-User-Email, X-User-Id, sometimes: X-User-Name
```

---

### `POST /post/create`

**Description:** Create a new post with image URL.

**Headers:**
```
LINK: https://s3.amazonaws.com/bucket/image1.jpg
```

**Response:** `true` or `false`

---

### `GET /post/getPosts?userId=X`

**Description:** Get list of posts by user.

**Response:**
```json
[
  {
    "id": 123,
    "link": "https://s3.amazonaws.com/bucket/image1.jpg"
  }
]
```

---

### `GET /post/countPosts/{id}`

**Description:** Get total number of posts for a user ID.

**Response:** `Long`

---

### `POST /post/addLike?id=X`

**Description:** Add or remove like on a post.

**Response:** `true` if action was successful

---

### `GET /post/hasLikeInPost?postId=X`

**Description:** Check if the current user liked the post.

**Response:** `true` / `false`

---

### `GET /post/likeCount?id=X`

**Description:** Get total like count on a post.

**Response:** `Integer`

---

### `POST /post/addComment?id=X`

**Description:** Add a comment to a post.

**Request Body:** raw `String`  
**Response:** `true`

---

### `GET /post/getComment?id=X`

**Description:** Get list of comments on a post.

**Response:**
```json
[
  {
    "userId": 1,
    "userName": "john",
    "comment": "Nice photo!"
  }
]
```

---

### `POST /post/createAvatar`

**Description:** Attach an avatar to the user profile.

**Headers:**
```
LINK: https://s3.amazonaws.com/bucket/avatar.jpg
```

**Response:** `true` / `false`

---

### `GET /post/getUserAvatar?userId=X`

**Description:** Get avatar URL for a user.

**Response:** `"https://s3.amazonaws.com/bucket/avatar.jpg"`

---

### `POST /post/getUserAvatars`

**Description:** Get avatar URLs for multiple users.

**Request Body:**
```json
[1, 2, 3]
```

**Response:**
```json
{
  "1": "url1",
  "2": "url2"
}
```

---

### `POST /post/watched?postID=X`

**Description:** Increase view count on a post.

**Response:** `void`

---

### `POST /post/getPostsForFeedNews`

**Description:** Get post details for feed based on sorted data.

**Request Body:**
```json
[
  {
    "userId": 1,
    "rating": 52
  }
]
```

**Response:**
```json
[
  {
    "id": 123,
    "link": "https://...",
    "userId": 1
  }
]
```

---

## 📈 rating-service

Handles user popularity and dynamic rating based on social activity.

**Headers (required):**
```
X-User-OwnID: <yourUserId>
X-Target-Id: <targetUserId>
Authorization: Bearer <token>
```

---

### `POST /rating/create`

**Description:** Create rating entry for current user  
**Response:** `true` / `false`

---

### `POST /rating/isAddToRating`

**Description:** Add/remove target user to/from rating list.

**Extra Header:**
```
X-Is-Add: true / false
```

**Response:** `void`

---

### `POST /rating/incDecRating?ratingType=FOLLOWERS`

**Description:** Increase or decrease rating by type (FOLLOWERS, LIKES, etc.)

**Request Param:**  
`ratingType = FOLLOWERS | LIKES | COMMENTS | VIEWS`

**Response:** `void`

---

### `GET /rating/findByOwnIdSorted?page=X`

**Description:** Get sorted user rating data by page

**Response:**
```json
[
  {
    "userId": 2,
    "rating": 120,
    "weight": 0.75
  }
]
```

---

## 🔍 search-history

Stores and retrieves user search history.

**Headers (required):**
```
Authorization: Bearer <token>  
X-User-Id, X-User-Name, X-User-Email
```

---

### `POST /search/api/save`

**Description:** Save a new search term.

**Request Body:**
```json
{
  "search": "john"
}
```

**Response:** `void`

---

### `GET /search/api/get`

**Description:** Get current user’s search history.

**Response:**
```json
[
  {
    "search": "john",
    "timestamp": "2025-04-11T10:35:00"
  }
]
```

---

## 👥 friends-followers-service

Handles follow/unfollow logic, follower counts, top users, etc.

**Headers (required):**
```
Authorization: Bearer <token>  
X-User-Id, X-User-Name, X-User-Email
```

---

### `POST /ff/create/{id}`

**Description:** Create follow/follower entry for target user

**Response:** `true` / `false`

---

### `POST /ff/toggleFollow/{id}`

**Description:** Follow or unfollow a user

**Response:**  
`"Followed"` / `"Unfollowed"`

---

### `GET /ff/hasFollow/{id}`

**Description:** Check if you follow the user

**Response:** `true` / `false`

---

### `GET /ff/getFollowersCount/{id}`  
### `GET /ff/getFollowingCount/{id}`

**Description:** Get count of followers / following

**Response:** `Integer`

---

### `GET /ff/getFollowers/{id}?page=X`  
### `GET /ff/getFollowing/{id}?page=X`

**Description:** Get paginated list of followers/following

**Response:**
```json
[
  {
    "id": 1,
    "username": "john"
  }
]
```

---

### `GET /ff/getUserName`

**Description:** Get current user's username  
**Response:**
```json
{
  "id": 1,
  "username": "john"
}
```

---

### `GET /ff/top10Users`

**Description:** Get top 10 users by follower count

**Response:**
```json
[
  {
    "id": 2,
    "username": "topUser"
  }
]
```

---

## 📰 news-feed-service

Builds personalized feed using data from `post`, `rating`, and `followers`.

**Headers (required):**
```
Authorization: Bearer <token>  
X-User-Id, X-User-Email
```

---

### `GET /feed/getFeed?page=X`

**Description:** Get posts from followed users sorted by date & rating

**Response:**
```json
[
  {
    "postId": 123,
    "imageUrl": "https://...",
    "userId": 2,
    "rating": 80
  }
]
```

---

### ⚠️ Disclaimer

> **Note:** This documentation is intended for educational purposes.  
> Some example responses may be simplified or may not fully match the actual service output.  
> Always refer to the code for the most accurate implementation details.

---

### [⬅️ Back to Home](Home)
