## How I used AI tools during this project

I used AI tools mainly to help me understand unfamiliar parts of the codebase and to speed up my debugging process. When I encountered functions or modules that I did not fully understand, I asked AI to explain what they were doing in plain language and to walk through their logic with examples. This was especially helpful when I was trying to understand service functions, route behavior, and how different layers of the application connected.

I also used AI to trace the flow of requests across the app, such as how a route called a service function and how that service interacted with the database or other modules. This helped me understand the overall structure of the project and identify where a bug was likely occurring. In some cases, I used AI to help explain a bug clearly by summarizing the observed behavior and connecting it to the relevant code path.

Another way I used AI was to check whether the implementation matched the documented behavior in the docstrings and comments. I asked for help comparing the expected behavior against the actual code, especially when I was unsure whether a function was following its stated contract. I also used AI to help draft small test examples and think through edge cases that could reveal a bug.

In addition, AI helped me understand the purpose of different files and modules when I was first getting familiar with the project structure. That made it easier to navigate the codebase and focus on the relevant routes, services, and tests.

At the same time, I made sure to verify important conclusions myself. While AI was useful for explanation and tracing, I still checked the actual code, tested the behavior, and confirmed whether the suggested explanation was accurate. In a few cases, the AI explanation was incomplete or pointed me in the wrong direction, so I had to inspect the implementation directly and rely on the real code and test results to confirm the issue.



Here is a clear codebase map you can place in your submission doc:

## Codebase map

Before working on the bugs, I oriented myself around the main structure of the app and the way requests flow through it. The project is organized around a simple pattern: routes handle incoming HTTP requests, services contain the main business logic, and models define the database schema.

### Main files and their roles

- app.py
  - Initializes the Flask application and database setup.
  - Acts as the central entry point for the app.

- models.py
  - Defines the SQLAlchemy database models for users, songs, playlists, listening events, ratings, tags, friendships, and notifications.
  - This file is the core of the data layer and describes how the different entities relate to each other.

- routes/
  - Contains the API endpoints grouped by feature area:
    - feed: endpoints related to friends’ recent listening activity
    - playlists: endpoints for creating playlists and getting playlist contents
    - songs: endpoints for searching songs, rating songs, and recording listens
    - users: endpoints for user details, streaks, notifications, and reading notifications

- services/
  - Holds the actual business logic used by the routes.
  - Each service file focuses on one area of functionality:
    - feed_service.py: recent listening activity and feed logic
    - notification_service.py: creating and managing notifications
    - playlist_service.py: playlist creation, retrieval, and song ordering
    - search_service.py: searching songs and fetching a single song
    - streak_service.py: calculating and updating listening streaks

- tests/
  - Contains tests for key behaviors such as playlist handling, search behavior, and streak logic.

### Key data model ideas

The database is built around a few core entities:

- User: stores account information and streak-related data
- Song: stores song metadata and ownership/share information
- ListeningEvent: records when a user listened to a song
- Rating: stores a user’s rating for a song
- Playlist: represents a playlist created by a user
- Notification: stores alerts sent to users

There are also association tables such as:
- friendships: connects users as friends
- song_tags: links songs to tags
- playlist_entries: stores playlist membership, position, and who added the song

### Example data flow: getting playlist metadata

One clear flow in the app is:
1. A request is sent to the playlists endpoint, such as GET /<playlist_id>.
2. The route in routes/playlists.py receives the request and calls get_details(playlist_id).
3. The get_details function then calls get_playlist(playlist_id) in services/playlist_service.py.
4. The service looks up the playlist in the database through the Playlist model.
5. If the playlist exists, the service returns its metadata as a dictionary; if not, it raises a 404 error.
6. This shows the app’s general structure: routes handle incoming requests, services contain the business logic, and models store and retrieve the data.

### Another example: listening to a song updates a streak

Another important flow is:

1. The songs route receives a request to record a listen.
2. The route calls the listening logic in streak_service.py.
3. The service records the listening event and updates the user’s streak based on the date difference between the last listen and the new one.
4. The updated user state is saved back to the database.

### Pattern I noticed

A clear pattern in this codebase is that:
- routes are thin and mostly handle request/response concerns,
- services contain the core behavior and business rules,
- models define the persistent data structure.

This makes the app relatively easy to trace once you know the route-to-service-to-model flow.



## 1. Issue 1 — Listening streak keeps resetting

1. How you reproduced it
- I started from the route - POST "/<song_id>/listen" that records a listening event in songs.py and followed it into the streak update logic in streak_service.py.
- To confirm the problem, I exercised the listening flow and checked the behavior against test_streaks.py.
- The failing case was when a user’s last listened date was Saturday and the next listening event happened on Sunday. The streak should have increased from 1 to 2, but it reset to 1.

2. How you found the root cause
- I traced the request from the route into the service layer and inspected the code responsible for updating the user’s streak after a new listening event which is update_listening_streak(user, now).
- The logic that handled streak progression pointed to a specific branch that treated Sunday differently from other days.
- That was the point where I was confident I had found the actual cause rather than just a suspicious area.

3. The root cause
- The streak logic contained a condition that prevented the streak from increasing when the new listening event happened on Sunday.
- Because of that, the update fell into the reset path instead of the continuation path.
- As a result, a normal consecutive-day listen was treated as a broken streak.

4. Your fix and side-effect check
- I removed the Sunday-specific restriction so that a new listening event on the next day correctly increments the streak.
- This fixes the root cause because the service now treats consecutive-day listening as a continuation, which matches the intended streak rules.
- I then re-ran the relevant streak tests and checked the surrounding listening flow to confirm the fix did not introduce regressions.

---

## 2. Issue 5 — The last song in a playlist never shows up

1. **How you reproduced it**
   - I tested the playlist behavior and observed that the final item in the returned song list was missing.
   - This was confirmed through the relevant playlist-related flow and test coverage through test_playlists.py and also the get_playlist_songs(playlist_id) function from playlist_services. 

2. **How you found the root cause**
   - I inspected the playlist route GET "/<playlist_id>/songs" in playlists.py and followed it into playlist_service.py.
   - The issue became clear when I reviewed the logic that retrieves songs for a playlist and returns them in order which is get_playlist_songs(playlist_id).
   - The suspicious part was the slicing logic used while returning the playlist songs.

3. **The root cause**
   - The playlist songs list was being trimmed with a slicing expression that removed the last item.
   - As a result, the final song in the playlist never appeared in the returned data, even though it existed in the database.

4. **Your fix and side-effect check**
   - I removed the logic that excluded the last item and ensured the full list of playlist songs is returned.
   - This fixes the root cause because the playlist retrieval now includes every stored entry instead of dropping the final one.
   - I verified playlists with one song, multiple songs, and an empty playlist to ensure removing the slice did not affect ordering or playlist contents.

---

## 3. Issue 2 — Friends Listening Now shows people from yesterday

1. **How you reproduced it**
   - I reviewed the “Friends Listening Now” behavior and confirmed that recent activity from the previous day was being included.
   - This was reproduced by following the endpoint that returns friends’ recent listening activity by inputting the user-id which I got from seed_data. 

2. **How you found the root cause**
   - I examined the feed logic in feed_service.py, which powers the “Friends Listening Now” endpoint - "/<user_id>/listening-now". 
   - I traced the filtering logic that determines whether a listening event is recent enough to display.
   - The cutoff condition was the key area where the problem was happening.

3. **The root cause**
   - The service used a time-based cutoff of the last 24 hours.
   - That cutoff was too broad because it included events from the previous day, which should not appear in “Listening Now.”
   - In other words, the logic was checking for “within 24 hours” instead of “within today’s current day window.”

4. **Your fix and side-effect check**
   - I adjusted the filtering so that only events from the current day are included.
   - This fixes the root cause because the endpoint now shows only genuinely recent activity from today rather than yesterday’s activity.
   - I verified the change by reviewing the related feed behavior to ensure the endpoint now returns only the intended recent results.

---

## 4. Issue 4 — No notification when a friend rates a song

1. **How you reproduced it**
   - I inspected the song rating flow and compared it with the playlist-addition notification flow.
   - I confirmed that adding a song to a playlist triggered a notification, but rating a song did not.

2. **How you found the root cause**
   - I traced the rating action from songs.py endpoint - POST "/<song_id>/rate" into notification_service.py which has a function rate_song(user_id: str, song_id: str, score: int).
   - I compared the rating path with the playlist-addition path and noticed that one path created a notification while the other did not.

3. **The root cause**
   - After the rating was saved, the rate_song() function returned without invoking the notification creation logic. Unlike the playlist flow, there was no call to create and persist a Notification record, so the notification was never generated.
   - This meant the system recorded the rating but failed to notify the relevant user, unlike the playlist-addition behavior due to the architectural decision. 

4. **Your fix and side-effect check**
   - I added the missing notification step to the rating flow so that a rating triggers the appropriate notification.
   - This fixes the root cause because the action now produces the expected notification, matching the behavior of other user-interaction events.
   - I also verified that playlist notifications were still generated correctly after adding the rating notification, ensuring the change did not interfere with existing notification behavior.

## Screenshot of commits:

![Commits Screenshot](img.png)
