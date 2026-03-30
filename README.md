# customer-behavior-analysisimport pandas as pd
from collections import defaultdict

# Example: list of user events (timestamp, user_id, action)
events = [
    ("2026-03-01 08:00", "user1", "login"),
    ("2026-03-01 10:15", "user1", "view_page"),
    ("2026-03-01 11:30", "user2", "login"),
    ("2026-03-15 02:00", "user2", "login"),  # suspicious late hour
]

# Convert to DataFrame
df = pd.DataFrame(events, columns=["timestamp", "user_id", "action"])
df["timestamp"] = pd.to_datetime(df["timestamp"])

# Build per‑user baseline: count of logins per day
df["date"] = df["timestamp"].dt.date
df_logins = df[df["action"] == "login"]
user_daily_logins = df_logins.groupby(["user_id", "date"]).size().reset_index(name="login_count")

# Compute mean and std logins per day per user
user_stats = (
    user_daily_logins.groupby("user_id")["login_count"]
    .agg(["mean", "std"])
    .fillna(0)
)

threshold = 3  # treat Z‑score above this as anomalous

def is_anomaly(user, day_count, stats):
    mean = stats.loc[user, "mean"]
    std = stats.loc[user, "std"]
    if std == 0:
        return abs(day_count - mean) > threshold
    z_score = (day_count - mean) / std
    return z_score > threshold

# Flag anomalies
for _, row in user_daily_logins.iterrows():
    user = row["user_id"]
    cnt = row["login_count"]
    if user in user_stats.index:
        if is_anomaly(user, cnt, user_stats):
            print(f"ANOMALY: {user} on {row['date']} had {cnt} logins")
