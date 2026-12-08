# Manual acceptance checklist

- [ ] Register a Customer and log in; verify user document in MongoDB Atlas.
- [ ] Register a Provider; verify `providerStatus: Pending`.
- [ ] Register an Admin with `ADMIN_INVITE_CODE`; verify incorrect invite is rejected.
- [ ] Admin verifies provider; verify `providerStatus: Verified`.
- [ ] Customer creates booking; check `SH-YYYY-####` tracking number and initial history.
- [ ] Public tracking endpoint shows only limited tracking fields.
- [ ] Customer top-ups wallet; verify Payment record and User.walletBalance in MongoDB.
- [ ] Customer pays a booking using a unique idempotency key; retry same key and verify no duplicate charge.
- [ ] Provider updates booking through Accepted → On the way → In Progress → Completed.
- [ ] Customer cannot set provider-only statuses; unrelated users cannot access booking.
- [ ] Notification documents persist; unread count and mark-read work.
- [ ] Admin dashboard metrics and CSV export work.
- [ ] Refresh frontend dashboard and confirm persisted data reloads from API.

For API testing use Postman with `Authorization: Bearer <token>`. Never use real customer data in the demo.
