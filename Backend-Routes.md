## HTML
* `GET /` * `StaticPagesController#root` - homepage with feed of videos 

## API Endpoints
# users
* `GET /api/users/:userId` - show page for a channel where logged in user can view feed of channel's videos or subscribe
* `POST /api/users` - account creation

# session
* `POST /api/session` - login
* `DELETE /api/session` - logout

# videos
* `GET /api/videos/:videoId` - show page for a video
* `POST /api/videos` - upload a video
* `PATCH /api/videos/:videoId` - update a video
* `DELETE /api/videos/:videoId` - delete a video

# comments
* `GET /api/videos/:videoId/comments` - displays comments of the video
* `POST /api/videos/:videoId/comments` - create a comment for the video
* `PATCH /api/videos/:videoId/comments/:commentId` - edit a comment
* `DELETE /api/videos/:videoId/comments/:commentId` - delete a comment

# likes
* `POST /api/videos/:videoId/likes` - like, un-like, dislike, or un-dislike a video
* `POST /api/videos/:videoId/comments/:commentId/likes` - like, un-like, dislike, or un-dislike a comment