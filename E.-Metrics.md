## Table of Contents

- [Overview](https://github.com/cecairns/JourneyPro/wiki/A.-Overview)
- [Architecture](https://github.com/cecairns/JourneyPro/wiki/B.-Architecture)
- [UX Flow](https://github.com/cecairns/JourneyPro/wiki/C.-UX-Flow)
- [Database Schema](https://github.com/cecairns/JourneyPro/wiki/D.-Database-Schema)
- [Metrics](https://github.com/cecairns/JourneyPro/wiki/E.-Metrics)
- [API Documentation](https://github.com/cecairns/JourneyPro/wiki/F.-API-Documentation)
- [Backend Services](https://github.com/cecairns/JourneyPro/wiki/G.-Backend-Services)

## Metrics Description - HEART Framework
![HEART Framework](https://github.com/cecairns/JourneyPro/blob/main/src/Wiki/HEART%20Framework.png)

The HEART framework helps in defining and measuring user experience metrics, focusing on five key areas:

- **Happiness**: Measures user satisfaction, often through surveys like NPS.
- **Engagement**: Tracks user interaction with the app.
- **Adoption**: Measures how effectively the app attracts new users.
- **Retention**: Looks at how often users come back to the app over time.
- **Task Success**: Monitors how successfully users complete tasks within the app.

## Metrics Collection

#### Metric 1 - NPS (Net Promoter Score)
- **Collection Method**: At the end of the "Golden Path" or other major user flows, users are prompted with an NPS question. Their responses (a score between 0–10) are recorded in the backend database. This data is later aggregated to calculate the overall NPS score.
- **Purpose**: Measures user satisfaction and likelihood of recommending the app to others, providing insights into user happiness.

#### Metric 2 - Adoption
- **Collection Method**: Monitored through Firebase Authentication for successful sign-ups. Every time a user creates an account, a new entry is logged. Additionally, app install data is collected from Firebase and app store analytics for a broader adoption view.
- **Purpose**: Tracks how effectively the app attracts new users and converts them into registered users.

#### Metric 3 - DAU (Daily Active Users)
- **Collection Method**: Firebase Analytics provides built-in metrics for DAU and MAU. Daily active user counts are automatically tracked by Firebase based on user session activity.
- **Purpose**: Indicates user engagement by showing how many users actively use the app each day.

#### Metric 4 - Retention
- **Collection Method**: Firebase Analytics’ retention report shows user retention over time, such as 1-day, 7-day, and 30-day retention. This data is tracked automatically for all user sessions, helping to see how many users return to the app over these timeframes.
- **Purpose**: Measures how often users return to the app, offering insights into long-term user engagement.

#### Metric 5 - CTR (Click Through Rate)
- **Collection Method**: Firebase Analytics dashboard shows the amount of clicks on specific buttons. This is tracked automatically for all users by Firebase.
- **Purpose**: Helps measure user progression through key paths in the app and identifies where drop-offs might occur in the Golden Path.

