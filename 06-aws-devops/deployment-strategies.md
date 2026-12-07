# Deployment Strategies

Strategies used to release new application versions with minimal downtime and reduced deployment risk.

## Blue-Green Deployment

You maintain two identical environments:

- `Blue`: Current production version (V1).
- `Green`: New application version (V2).

You deploy V2 to Green, test it, and then switch all production traffic from Blue to Green.

**Example:**

1. Blue is running V1 and serving 100% of users.
2. Deploy V2 to Green.
3. Test Green.
4. Switch traffic from Blue to Green.
5. Now Green serves 100% of users.

If V2 has a problem, switch traffic back to Blue.

**Advantages:**

- Quick rollback.
- Minimal downtime.
- New version can be tested before receiving production traffic.

**Disadvantage:**

- Requires resources for two environments.

---

## Canary Deployment

In Canary deployment, you release the new version to a small percentage of users first.

**Example:**

Suppose you have 10,000 users.

1. Deploy V2.
2. Route 5% of traffic to V2 and 95% to V1.
3. Monitor errors, performance and application health.
4. If everything looks good, increase V2 traffic to 25%.
5. Then 50%.
6. Finally, 100%.

If V2 has issues, route traffic back to V1.

**Advantages:**

- Reduces risk by exposing the new version to fewer users initially.
- Real production feedback.
- Gradual rollout.

**Disadvantages:**

- Requires traffic management and monitoring.
- Both versions need to run simultaneously during rollout.
