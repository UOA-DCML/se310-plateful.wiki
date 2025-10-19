# Assignment 2 Mistakes

### **Insufficient Testing** of Time-Decay Logic
During the implementation of the "Popular Restaurants" feature, we introduced time-decay logic to rank restaurants based on recent clicks and upvotes. However, we didn't write comprehensive unit tests for edge cases (e.g., restaurants with no recent activity, timezone differences, or when the 24-hour window crosses midnight). This resulted in unexpected behavior during manual testing and a few runtime errors in production.

**Actions taken:** 
- [x] Added **unit tests** covering edge cases for time-decay calculations.
- [x] Implemented **integration tests** to verify the Popular section's ranking accuracy.
- [x] Updated the **testing checklist** in the PR template to include time-based logic verification.

### **Performance Bottleneck** in Recommendations Endpoint
When implementing the `/api/recommendations` endpoint for the "For You" feed, we initially performed database queries inside a loop to fetch user interaction data. This caused significant performance degradation when testing with realistic user profiles that had many interactions (likes, saves, clicks). The endpoint took several seconds to respond, which violated our performance guardrails.

**Actions taken:**
- [x] Refactored to use **bulk queries** and database aggregation pipelines.
- [x] Added **query performance monitoring** and logging for slow endpoints.
- [x] Documented **performance benchmarks** in the API documentation.
- [x] Set up **load testing** as part of the CI pipeline to catch similar issues early.

### **Inadequate Handling** of Cold-Start Problem
We underestimated the complexity of the cold-start problem for new users in the AI-powered recommendations feature. Initially, our implementation returned an empty "For You" feed when users had no interaction history, which resulted in a poor user experience. We didn't implement the fallback logic discussed in Meeting 2 until late in the development cycle.

**Actions taken:**
- [x] Implemented **fallback recommendations** using general popularity metrics.
- [x] Added **onboarding preference selection** to gather initial user signals.
- [x] Created **documentation** explaining the cold-start strategy in the data flow doc.
- [x] Added **UX copy** to guide new users through their first interactions.

### **Missing Privacy Controls** for User Data Collection
While instrumenting likes, saves, and clicks for training signals, we initially didn't implement opt-out functionality or provide clear privacy disclosures. This oversight was caught during a code review but could have led to compliance issues and user trust concerns. The root cause was focusing on feature functionality before considering privacy requirements.

**Actions taken:**
- [x] Added **user preferences** page with opt-out toggle for data collection.
- [x] Updated **privacy policy** and added in-app disclosure about data usage.
- [x] Implemented **data anonymization** for stored interaction events.
- [x] Added **privacy checklist** to PR template for features involving user data.

### **Incomplete README Updates** After Script Changes
During A2 development, we standardized the root npm scripts to support dual-service development (`npm start`, `npm run dev:frontend`, `npm run dev:backend`). However, we forgot to update the README's "Quick Start" and "Available Commands" sections to reflect these changes. This caused confusion for team members and reviewers who tried to run the project using outdated commands.

**Actions taken:**
- [x] Updated **README sections** with current script commands and examples.
- [x] Added **"Demo Path" section** documenting the recommended way to run both services.
- [x] Created a **CHANGELOG.md** to track changes to setup instructions.
- [x] Added reminder in **Meeting 5 agenda** to verify documentation before hand-in.
