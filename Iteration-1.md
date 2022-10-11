# Goal
Prototyping a working web application with basic components for a review-aggregation site, Review and Film. In which, users can search for their film, post their review and view other reviews.

# Features
1. A search widget that users can use to search for their film.
2. Users can view the film details when completing their search.
3. Users can see the reviews of that film on the film details page.
4. Users can post a review on the film.
5. Films are lazily constructed when user opens a film that doesn't exist in the database.
   * Massively fetching data from the API all at once is not encouraged!

# Acceptance Criteria
1. Search widget works as intended.
2. Film details page display the film data correctly.
3. Reviews are listed in the film details page.
4. Users can create, edit, delete reviews.