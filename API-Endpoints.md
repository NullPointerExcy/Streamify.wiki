# [API Endpoints Documentation](#api_endpoints)

## SiteSettingsController

**Base URL:** `/api/v1/settings`

| Method | Endpoint          | Description                        |
|--------|-------------------|------------------------------------|
| GET    | `/`               | Retrieves all site settings         |
| GET    | `/{id}`           | Retrieves specific site settings by ID |
| POST   | `/`               | Creates new site settings           |
| PUT    | `/`               | Updates existing site settings      |
| DELETE | `/{id}`           | Deletes site settings by ID         |

---

## AuthController

**Base URL:** `/api/v1/auth`

| Method | Endpoint          | Description                        |
|--------|-------------------|------------------------------------|
| POST   | `/register`       | Registers a new user                |
| POST   | `/login`          | Authenticates a user and returns a JWT token |

---

## BackgroundImageController

**Base URL:** `/api/v1/background-images`

| Method | Endpoint          | Description                        |
|--------|-------------------|------------------------------------|
| GET    | `/`               | Retrieves all background images     |
| GET    | `/{id}`           | Retrieves a specific background image by ID |
| POST   | `/upload-background` | Uploads a background image as a Base64 encoded string |
| POST   | `/`               | Adds a new background image          |
| PUT    | `/{id}`           | Updates an existing background image by ID |
| DELETE | `/{id}`           | Deletes a background image by ID    |

---

## TopicController

**Base URL:** `/api/v1/topics`

| Method | Endpoint                          | Description                        |
|--------|-----------------------------------|------------------------------------|
| GET    | `/`                               | Retrieves all topics                |
| GET    | `/{id}`                           | Retrieves a specific topic by ID     |
| GET    | `/user/{id}`                      | Retrieves all topics by a user ID    |
| POST   | `/`                               | Adds a new topic                    |
| PUT    | `/{topicId}/addComment/{commentId}` | Adds a comment to a specific topic   |
| DELETE | `/{id}`                           | Deletes a topic by ID                |

---

## UserController

**Base URL:** `/api/v1/users`

| Method | Endpoint                          | Description                        |
|--------|-----------------------------------|------------------------------------|
| GET    | `/`                               | Retrieves all users                 |
| GET    | `/{id}`                           | Retrieves a specific user by ID      |
| PUT    | `/`                               | Updates an existing user             |
| PUT    | `/addWatchedVideo/{userId}`        | Adds a watched video to a user       |
| PUT    | `/addWatchTime`                   | Adds watch time to a user            |
| POST   | `/upload-user-image`               | Uploads a user profile image         |
| DELETE | `/`                               | Deletes a user                      |

---

## VideoController

**Base URL:** `/api/v1/videos`

| Method | Endpoint                          | Description                        |
|--------|-----------------------------------|------------------------------------|
| GET    | `/`                               | Retrieves all videos                |
| GET    | `/{id}`                           | Retrieves a specific video by ID     |
| POST   | `/`                               | Adds a new video                    |
| POST   | `/upload/{id}`                    | Uploads a video file                 |
| PUT    | `/{id}/view`                      | Increments the viewer count          |
| PUT    | `/{id}`                           | Updates an existing video            |
| DELETE | `/{id}`                           | Deletes a video by ID                |

---

## VideoStreamingController

**Base URL:** `/api/v1/videos/stream`

| Method | Endpoint                          | Description                        |
|--------|-----------------------------------|------------------------------------|
| GET    | `/{id}`                           | Streams a video by ID               |
| GET    | `/hls/{id}/{filename}`             | Streams an HLS video segment         |

---

## WatchedVideoController

**Base URL:** `/api/v1/watched-videos`

| Method | Endpoint                          | Description                        |
|--------|-----------------------------------|------------------------------------|
| GET    | `/user/{userId}`                   | Retrieves watched videos by user ID |

---

## WatchListController

**Base URL:** `/api/v1/watchlists`

| Method | Endpoint                          | Description                        |
|--------|-----------------------------------|------------------------------------|
| GET    | `/users/{userId}`                  | Retrieves a user's watch list       |
| POST   | `/users/{userId}/{videoId}`         | Adds a video to a user's watch list |
| DELETE | `/users/{userId}/{videoId}`         | Removes a video from a watch list   |

---

## CommentController

**Base URL:** `/api/v1/comments`

| Method | Endpoint          | Description                        |
|--------|-------------------|------------------------------------|
| GET    | `/`               | Retrieves all comments              |
| GET    | `/{id}`           | Retrieves a specific comment by ID  |
| GET    | `/user/{id}`      | Retrieves all comments made by a specific user |
| POST   | `/`               | Adds a new comment                  |
| DELETE | `/{id}`           | Deletes a comment by ID             |

---

## ConfigController

**Base URL:** `/api/v1/configs`

| Method | Endpoint          | Description                        |
|--------|-------------------|------------------------------------|
| GET    | `/`               | Retrieves all configuration settings |
| POST   | `/`               | Adds a new configuration            |
| GET    | `/{key}`          | Retrieves a configuration by its key |
| PUT    | `/`               | Updates an existing configuration   |

---

## FeatureController

**Base URL:** `/api/v1/features`

| Method | Endpoint          | Description                        |
|--------|-------------------|------------------------------------|
| GET    | `/`               | Retrieves all features              |
| GET    | `/{id}`           | Retrieves a specific feature by ID  |
| PUT    | `/`               | Updates an existing feature          |

---

## GameController

**Base URL:** `/api/v1/games`

| Method | Endpoint          | Description                        |
|--------|-------------------|------------------------------------|
| GET    | `/`               | Retrieves all games                 |
| GET    | `/{id}`           | Retrieves a specific game by ID     |
| POST   | `/upload-cover`   | Uploads a cover image as a Base64 encoded string |
| POST   | `/`               | Adds a new game                     |
| PUT    | `/{id}`           | Updates an existing game by ID      |
| DELETE | `/{id}`           | Deletes a game by ID                |

---

## GenreController

**Base URL:** `/api/v1/genres`

| Method | Endpoint          | Description                        |
|--------|-------------------|------------------------------------|
| GET    | `/`               | Retrieves all genres                |
| GET    | `/{id}`           | Retrieves a specific genre by ID    |
| POST   | `/`               | Adds a new genre                    |
| PUT    | `/{id}`           | Updates an existing genre by ID     |
| DELETE | `/{id}`           | Deletes a genre by ID               |

---

## GuestViewController

**Base URL:** `/api/v1/guest-views`

| Method | Endpoint          | Description                        |
|--------|-------------------|------------------------------------|
| GET    | `/`               | Retrieves all guest views           |

---

## PlaylistController

**Base URL:** `/api/v1/playlists`

| Method | Endpoint          | Description                        |
|--------|-------------------|------------------------------------|
| GET    | `/`               | Retrieves all playlists             |
| GET    | `/{id}`           | Retrieves a specific playlist by ID |
| POST   | `/`               | Adds a new playlist                 |
| PUT    | `/{id}`           | Updates an existing playlist by ID  |
| POST   | `/upload-cover`   | Uploads a cover image as a Base64 encoded string |
| PUT    | `/{playlistId}/videos/{videoId}` | Adds a video to a specific playlist |
| PUT    | `/{playlistId}/videos` | Updates the list of videos in a playlist |
| DELETE | `/{playlistId}/videos/{videoId}` | Removes a video from a playlist |
| DELETE | `/{id}`           | Deletes a playlist by ID            |
