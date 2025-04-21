# Metrics

## Purpose  
Describe how user experience is measured using the HEART framework and detail how metrics are collected throughout the ClassLink app.

---

## HEART Framework Overview

**HEART** is a user-centered framework for measuring product experience across five key dimensions:

| Metric        | Description |
|---------------|-------------|
| **Happiness** | Measures user satisfaction (e.g., feedback, ratings) |
| **Engagement** | Frequency, depth, or intensity of user interaction |
| **Adoption** | How many new users are starting to use the app |
| **Retention** | How many users return and continue using the app over time |
| **Task Success** | Measures efficiency, effectiveness, and error rates during user tasks |

---

## Metrics Collection

**Overview:**  
Describes how metrics are tracked and stored using Firebase services, and how they correspond to the HEART dimensions.

**Tools Used:**
- **Firebase Analytics**: Tracks user interactions, session durations, page transitions
- **Custom Events**: Logged for specific actions (e.g., tutor booked, session joined, filter used)
- **Remote Config**: Used for A/B testing, with event tracking tied to variant exposure

**Examples of Tracked Events:**
- `login_success`: User successfully logs in *(Adoption)*
- `session_joined`: User joins a study session *(Engagement / Task Success)*
- `filter_used`: Filters applied on study session feed *(Engagement)*
- `tutor_messaged`: First message sent to tutor *(Happiness / Task Success)*
- `home_page_views`: Tracks how often the app is opened *(Retention)*

---

## Metric Storage & Reporting

- All events are sent to **Firebase Analytics** and can be visualized through the Firebase Console or BigQuery for advanced analysis.
- Custom dashboards may be added for summarizing user engagement trends based on HEART.

---

## Notes

- Metrics tied to A/B testing variants are also discussed in the [Backend Services](./Backend-Services) page.
- For additional metric tracking (e.g., form completions, drop-offs), analytics parameters may be expanded as the app scales.
