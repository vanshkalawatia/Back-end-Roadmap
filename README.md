# Backend Roadmap: Levels, FastAPI Path, DSA Plan

A self-assessment checklist, a week-by-week FastAPI path, a 16-week DSA plan, and a fallback ladder for the Python / FastAPI backend journey.

**Contents:** Level system · FastAPI learning path · DSA roadmap · Fallback ladder · Protecting yourself from falling

## How to use it

- Tick an item only if you can do it **without a tutorial or AI writing it for you**, and you have proof: a GitHub link, a live URL, a solved problem, or a mock interview you passed.
- A level is **cleared at 80% or more**. Your current level is the highest one where it and every level below it are cleared.
- Your **weakest section** is next week's focus. Don't start the next level's items until the current level is cleared, except DSA, which runs in parallel from Level 1.
- Re-check once a month. Write the date and your score at the bottom of each level.

## Level 0: Foundation

- [ ] Write Python functions, classes, and OOP without looking things up
- [ ] Handle exceptions, read and write files, and work with JSON
- [ ] Use virtual environments and pip
- [ ] Use Git daily: commit, branch, merge, resolve a conflict, push to GitHub
- [ ] Be comfortable in the terminal (navigate, run scripts, read logs)
- [ ] Explain how HTTP works: methods, status codes, headers, request and response

*Unlocks: you can start building. Not employable yet.*

## Level 1: API Builder

- [ ] Build a FastAPI CRUD app with path, query, and body parameters
- [ ] Validate data with Pydantic models
- [ ] Use dependency injection
- [ ] Return correct status codes and error responses
- [ ] Write basic SQL: SELECT, JOIN, GROUP BY, INSERT, UPDATE, DELETE
- [ ] Connect PostgreSQL with SQLAlchemy and run migrations with Alembic
- [ ] Push one complete project to GitHub with a proper README
- [ ] Solve 30+ DSA problems (arrays, strings, hashing)

*Unlocks: you can follow a tutorial-level job spec. Still no proof for employers.*

## Level 2: Production-Ready Builder

- [ ] Implement JWT authentication with hashed passwords and role-based access
- [ ] Write tests with pytest (at least 10 meaningful tests)
- [ ] Dockerize the app
- [ ] Deploy it on a live URL that works when someone else opens it
- [ ] Manage config with environment variables, never hardcoded secrets
- [ ] Add logging and centralized error handling
- [ ] Add pagination, filtering, and input validation
- [ ] Set up a CI pipeline (GitHub Actions) that runs your tests
- [ ] Solve 80+ DSA problems (add two pointers, sliding window, stacks, recursion)

*Unlocks: freelance gigs and small-startup internship applications.*

## Level 3: Junior Backend Engineer

- [ ] Use Redis for caching and explain your invalidation strategy
- [ ] Run background jobs (Celery, ARQ, or similar)
- [ ] Implement rate limiting
- [ ] Explain async vs sync in FastAPI and when each is right
- [ ] Add database indexes and fix an N+1 query problem, with before and after proof
- [ ] Have 2-3 deployed projects, one with real users (even 20)
- [ ] Have a clean resume, LinkedIn, and GitHub profile that match each other
- [ ] Read someone else's codebase and fix an issue or send a pull request
- [ ] Solve 150+ DSA problems (add trees, binary search, basic graphs)

*Unlocks: startup internships and good freelance clients. This is your income floor.*

## Level 4: Interview-Ready

- [ ] Solve easy problems in about 15 minutes and unseen mediums in 30-40 minutes
- [ ] Write SQL with window functions, subqueries, and complex joins
- [ ] Explain OS basics: processes vs threads, memory, deadlocks
- [ ] Explain DBMS basics: ACID, normalization, transactions, indexing
- [ ] Explain networking basics: TCP vs UDP, DNS, HTTPS, REST vs other styles
- [ ] Defend every design choice in your projects for 15 minutes without bluffing
- [ ] Complete 5+ mock interviews with a friend, a peer, or a platform
- [ ] Solve 250+ DSA problems (add DP basics, heaps, graphs)

*Unlocks: mid-size product companies, GCCs, and good startups.*

## Level 5: Big-Tech Candidate

- [ ] Solve 350+ DSA problems and clear mediums consistently, with some hards
- [ ] Pass timed online-assessment style practice under real conditions
- [ ] Explain system design basics: load balancers, caching, queues, database scaling, CAP trade-offs
- [ ] Design a URL shortener, a rate limiter, and a notification system on a whiteboard
- [ ] Complete one real internship or paid freelance engagement
- [ ] Have a public track record (consistent GitHub activity, a technical write-up, or contest participation)
- [ ] Have talked to 10+ engineers and asked for referrals
- [ ] Complete 10+ mock interviews, including system design

*Unlocks: strong product companies and big-tech online assessments.*

## Level 6: Offer-Ready

- [ ] Apply to 30+ targeted roles a month with tailored resumes
- [ ] Hold 10+ referral conversations that turned into submitted referrals
- [ ] Clear at least one online assessment at a top company
- [ ] Pass at least one final-round interview loop
- [ ] Have a rejection log: what failed, what you fixed, and when you retried

*Unlocks: real offers. At this level, rejection stops being a verdict and becomes data.*

## Level to ladder map

- **Level 2-3:** Freelance income and the floor of your ladder
- **Level 3-4:** Startups and strong mid-size product or GCC roles
- **Level 5:** Strong product companies and big-tech online assessments
- **Level 6:** Big-tech offers

## Monthly self-check log

| Date | Current level | Score on next level | Weakest section | One fix for next month |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

---

## FastAPI learning path (Weeks 2-14)

Week 1 (Python basics) is skipped. Weeks run Sunday to Saturday. Phase 1 starts Sun 15 Nov 2026 and ends Sat 13 Feb 2027. By the end you should clear Level 2 and be close to Level 3.

| Week | Dates | Focus | Done when |
| --- | --- | --- | --- |
| 2 | 15-21 Nov | FastAPI basics: routing, path/query/body params, Pydantic models | In-memory CRUD API runs and returns correct status codes |
| 3 | 22-28 Nov | HTTP in depth, error handling, project structure, dependency injection | API split into routers, schemas, and dependencies |
| 4 | 29 Nov-5 Dec | SQL and PostgreSQL: SELECT, JOIN, GROUP BY, indexes | You can write 15 queries on a sample database from memory |
| 5 | 6-12 Dec | SQLAlchemy and Alembic, connecting the API to Postgres | API reads and writes real data; a migration is applied |
| 6 | 13-19 Dec | **Project 1** build (for example a task or expense tracker API) | Complete CRUD with database, README, pushed to main GitHub |
| 7 | 20-26 Dec | Auth: password hashing, JWT, role-based access | Protected endpoints work; passwords never stored in plain text |
| 8 | 27 Dec-2 Jan | Testing with pytest and a test database | 10+ meaningful tests pass |
| 9 | 3-9 Jan | Docker, environment variables, logging | App runs in a container with no hardcoded secrets |
| 10 | 10-16 Jan | Deploy Project 1 live, add CI with GitHub Actions | Live URL works for someone else; CI runs your tests |
| 11 | 17-23 Jan | Pagination, filtering, validation; start **Project 2** | Project 2 has a design and first endpoints |
| 12 | 24-30 Jan | Redis caching and rate limiting | Cached endpoint with a stated invalidation strategy |
| 13 | 31 Jan-6 Feb | Background jobs and async in FastAPI | A background task runs; you can explain async vs sync |
| 14 | 7-13 Feb | Polish and deploy Project 2; clean resume, LinkedIn, GitHub | Two deployed projects; Level 2 checklist cleared |

After Week 14: add real users to one project, open an issue or pull request on someone else's repo, and start applying for internships and freelance work.

## DSA roadmap (16 weeks, about 1.5 hours a day)

Starts Sun 15 Nov 2026 and ends Sat 6 Mar 2027. Target about 9 problems a week, which lands near the Level 3 count of 150 by the end. Solve in Python.

| Week | Dates | Topic |
| --- | --- | --- |
| 1 | 15-21 Nov | Big-O, arrays, strings |
| 2 | 22-28 Nov | Hashing: maps, sets, frequency counting |
| 3 | 29 Nov-5 Dec | Two pointers |
| 4 | 6-12 Dec | Sliding window |
| 5 | 13-19 Dec | Prefix sums, sorting, intervals |
| 6 | 20-26 Dec | Stacks and queues, monotonic stack |
| 7 | 27 Dec-2 Jan | Linked lists |
| 8 | 3-9 Jan | Recursion and backtracking |
| 9 | 10-16 Jan | Binary search |
| 10 | 17-23 Jan | Trees: traversals, DFS and BFS |
| 11 | 24-30 Jan | Binary search trees and tree problems |
| 12 | 31 Jan-6 Feb | Heaps and priority queues |
| 13 | 7-13 Feb | Graphs: BFS, DFS, connected components |
| 14 | 14-20 Feb | Graphs: topological sort, Dijkstra basics |
| 15 | 21-27 Feb | Dynamic programming: 1D |
| 16 | 28 Feb-6 Mar | Dynamic programming: 2D basics, review, one timed mock test |

**Weekly routine**

- [ ] Learn the pattern first, then solve problems of that pattern
- [ ] Attempt each problem for 25-30 minutes before looking at a hint
- [ ] Write every missed problem in a mistakes log (what pattern, what you missed)
- [ ] Re-solve last week's missed problems from scratch
- [ ] Do one timed medium on Saturday: 30-40 minutes, no hints

**After the 16 weeks (Mar-Dec 2027)**

- Keep 1 hour a day going. About 250 problems by mid-2027 (Level 4), about 350 by the end of 2027 (Level 5).
- Add timed online-assessment practice, harder DP and graphs, and system design basics.
- Do not chase 1000 problems. Review and repetition beat volume.

## Fallback ladder

If you miss the top rung, you land one rung down, not at zero. The same preparation serves every rung.

- **Top:** Google, Microsoft, Amazon, Atlassian, Uber, and similar companies
- **Next:** Well-funded startups and strong product companies
- **Next:** Global capability centers (GCCs) and mid-size SaaS companies
- **Floor:** Freelance backend work plus a real portfolio

The floor still beats most tier-3 graduates, because you will have shipped, deployed, and earned.

## Protecting yourself from falling

- **Minimum day:** On bad days, do 45 minutes: one DSA problem and one commit. Never a zero day.
- **Two-miss rule:** Miss one day and it's fine. Miss two and you restart the next day with the minimum day, not with guilt.
- **Weekly review:** Ask what you shipped, not what you watched.
- **Sleep:** A late-night study window works only if you sleep properly. Most plans like this die from burnout, not from lack of talent.
- **Don't compare:** Others' offers and LinkedIn posts are highlight reels.
- **Avoid a blank gap year:** If you take a drop year after graduating, spend it interning, freelancing, or working, not only preparing.
