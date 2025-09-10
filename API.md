# API

Applications
- POST /api/applications/{id}/status
  Body:
  {
    "status": "InterviewScheduled",
    "notes": "Scheduled for 10/05 2pm"
  }
  Response:
  {
    "success": true,
    "badgeClass": "badge-modern bg-info"
  }

Jobs (example, if enabled)
- GET /api/jobs
- POST /api/jobs
Auth and validation should be applied as needed.