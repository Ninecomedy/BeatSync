# Comments implementation

The formerly planned feature is implemented in src/ui/app.js and src/firebase/service.js. Each score uses scores/{scoreId}/comments/{commentId}; ranking never replaces the score document ID.

Signed-in users can read and post comments. Owners can edit or delete their own comments. Firestore Rules validate ownership, profile name, parent score, timestamps and text length (1–280 characters). Existing avatars are displayed with an initial fallback.

Keep existing comments and reactions when changing ranking or catalog display. Historical TEST-REPORT entries describe earlier milestones and do not represent the current feature status.
