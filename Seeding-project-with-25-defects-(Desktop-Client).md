# Defect Log

Defect # | Defect | Output before seeding | Output after seeding | Suggested correction | Black / White box testing | Severity
--- | ------- | ---------- | ---------- | ---------- | ---- | ---
1 | Channel title field can be submitted while empty | Error message stating "The title field is required" after submitting | Redirect to the channel's page with an empty title field | Restore validation checks to the Channel's title field before saving | Black | 2