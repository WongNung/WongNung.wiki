# Goal
Prototyping a killer feature of the application, the **Feed** that can be *scrolled infinitely*. Adding more functionalities to the Review's interface such as upvoting, downvoting and reporting. Assembling modular pieces of website into more concrete interface.

# Features
1. A feed as the root page that authenticated users can view and scroll to get more content (until the feed has nothing more to offer.)
2. Users can view reviews for each film by visiting respective film details pages.
3. Users can show their thoughts on any film reviews by upvoting and downvoting.
4. Users can report any film reviews they found inappropriate.

# Acceptance Criteria
1. A feed should be able to scroll indefinitely until no more content can be requested.
2. A film details page must show all the reviews for that specific film in the database.
3. Upvoting and downvoting count must be independent from each user per review.
4. Any upvote or downvote per review that user has already given must be singular. Whenever, the user decides to interact again it should either cancel their vote or change to opposite vote.
5. Users can create reports for any film reviews.
6. User interface (especially new elements) should follow the guidelines of our design.

# Retrospective
## What went right?
* We tried out pair programming (frontend has direct contact with backend), instead of working separately. The results were that our performance is now better than the first iteration.
* With better understanding of tools, we were able to implement things and ideas faster.
* User interface and user experience is now pretty much structured and decent.

## What went wrong?
* Our code coverage is too much hidden from the eyes of developers. Our current coverage is only at 50~% and that is not acceptable.
* We store review content as plain text; Users will have control over how they format their review.

## What to do to improve?
* Set standard for code coverage, these will be target coverage for each iteration now,
  |Iteration|Minimum Coverage|
  |:-:|:-:|
  |3|~70%|
  |4|~80%|
  |...|~90%|
* Study and use a WYSIWYG editor in the next iteration. Additionally, learn about sanitizing payloads from requests that include HTML.
* Prepare for deployment early on. Dockerfile is in progress, but there are more things we need to configure before deploying. (NGINX, Docker Compose etc.)