# Goals
Prototyping another killer feature of this application, the Fandom feature; A feature that users can group up and form communities with other users of similar interests. Additionally, users can have any Film, Review and Fandom saved for later visit.

# Features
1. Users can visit and join an existing Fandom.
2. Users visiting Fandom will see a feed containing reviews that are associated with the Fandom tag.
3. Users will be prompted to create a new Fandom if the one they queried for does not exist.
4. Users can save any Film, Review and Fandom to their list for later visit.

# Acceptance Criteria
1. A Fandom should have a feed of tagged reviews in its overview page.
2. A Fandom should list users correctly.
3. Film, Review and Fandom can be saved (bookmarkable)

# Retrospective
## What went right?
* Most of the features are working according to our requirements. Our project may be seeing light in the next iteration or two.
* Backend and frontend still uses pair programming which is proven to be the most efficient way to work on a group of features.
* From last iteration that code coverage is hidden, after setting minimum goal for coverage, we are encouraged to make more tests.

## What went wrong?
* One of the features is pushed to next iteration due to less time to work on project this week.
* Some of the features and commits skipped code review, this might come back to be problems later.
* Django tests only test views on loaded but not waited. So, HTMX-based views cannot truly be tested. End-to-end testing is required.

## What to do to improve?
* Embrace code review more and make sure that source code conforms to our standards.
* Study web automation tools such as Selenium for E2E testing.