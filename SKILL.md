---
name: jira-gitlab
description: Manage Jira tasks and GitLab merge requests for the ALLOWEB project. Use this skill when the user asks about Jira issues, task statuses, GitLab pipelines, or merge requests.
argument-hint: "[action] e.g. 'my tasks', 'pipeline status', 'check MR'"
---

# Jira & GitLab Management Skill

## Credentials

### Jira
- **URL**: http://jira.nautilus.allo.ua
- **Bearer Token**: `<JIRA_BEARER_TOKEN>`
- **Login**: <JIRA_LOGIN> (fallback basic auth if token expires)
- **Password**: <JIRA_PASSWORD> (fallback only)
- **User**: Іськов Антон Олекандрович

### GitLab
- **URL**: https://gitlab.allo.net.ua
- **Project ID**: 52
- **Project path**: alloua/catalog-service
- **API Token**: <GITLAB_API_TOKEN>
- **SSH user**: <GITLAB_SSH_USER>

---

## Jira Operations

### Authentication
Use Bearer token for all Jira REST API calls:
```bash
TOKEN="<JIRA_BEARER_TOKEN>"
# Use: -H "Authorization: Bearer $TOKEN"
```

Fallback (if token expires): `-u <JIRA_LOGIN>:<JIRA_PASSWORD>`

### REST API Base
```
http://jira.nautilus.allo.ua/rest/api/2
```

### Get My Tasks (by status)
```bash
TOKEN="<JIRA_BEARER_TOKEN>"
# Get all unresolved tasks assigned to me, ordered by status
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://jira.nautilus.allo.ua/rest/api/2/search?jql=assignee=currentUser()+AND+resolution=Unresolved+ORDER+BY+status+ASC&fields=key,summary,status&maxResults=50"
```

### Get Tasks by Specific Status
Available statuses in this Jira:
- **In Progress** - actively being worked on
- **Comment** - needs a comment/response (similar to "Code Review")
- **To Do** - not yet started
- **Ready for deploy** - code done, waiting deploy
- **Dev branch** - merged to dev
- **Production** - deployed
- **Canceled** - cancelled tasks
- **paused** - paused work
- **Code Review** - sent for code review (transition ID 51)

Note: "Review", "QA", "Closed", "Done" do NOT exist as status names.

```bash
TOKEN="<JIRA_BEARER_TOKEN>"
# Get tasks in specific status
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://jira.nautilus.allo.ua/rest/api/2/search?jql=assignee=currentUser()+AND+status+in+(\"In Progress\",\"Comment\")+ORDER+BY+status+ASC&fields=key,summary,status&maxResults=50"
```

### Get Single Issue Details
```bash
TOKEN="<JIRA_BEARER_TOKEN>"
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://jira.nautilus.allo.ua/rest/api/2/issue/ALLOWEB-528?fields=summary,status,description,comment,assignee,priority"
```

### Add Comment to Issue
```bash
TOKEN="<JIRA_BEARER_TOKEN>"
curl -s -H "Authorization: Bearer $TOKEN" \
  -X POST -H "Content-Type: application/json" \
  "http://jira.nautilus.allo.ua/rest/api/2/issue/ALLOWEB-528/comment" \
  -d '{"body": "Comment text here"}'
```

### Transition Issue (Change Status)
First get available transitions:
```bash
TOKEN="<JIRA_BEARER_TOKEN>"
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://jira.nautilus.allo.ua/rest/api/2/issue/ALLOWEB-528/transitions" | python3 -c "
import sys,json; d=json.load(sys.stdin)
for t in d['transitions']: print(f'{t[\"id\"]}: {t[\"name\"]} → {t[\"to\"][\"name\"]}')"
```
Then apply:
```bash
curl -s -o /dev/null -w "%{http_code}" -H "Authorization: Bearer $TOKEN" \
  -X POST -H "Content-Type: application/json" \
  "http://jira.nautilus.allo.ua/rest/api/2/issue/ALLOWEB-528/transitions" \
  -d '{"transition": {"id": "TRANSITION_ID"}}'
# Known: In Review (→ Code Review)=51, Canceled=141
```

---

## GitLab Operations

### API Authentication
Always include header: `PRIVATE-TOKEN: <GITLAB_API_TOKEN>`

### Check Pipeline Status
```bash
# Get latest pipelines for a branch
curl -s --header "PRIVATE-TOKEN: <GITLAB_API_TOKEN>" \
  "https://gitlab.allo.net.ua/api/v4/projects/52/pipelines?ref=BRANCH_NAME&per_page=5"
```

### Get Pipeline Jobs
```bash
curl -s --header "PRIVATE-TOKEN: <GITLAB_API_TOKEN>" \
  "https://gitlab.allo.net.ua/api/v4/projects/52/pipelines/PIPELINE_ID/jobs"
```

### Get Job Logs (for debugging failures)
```bash
curl -s --header "PRIVATE-TOKEN: <GITLAB_API_TOKEN>" \
  "https://gitlab.allo.net.ua/api/v4/projects/52/jobs/JOB_ID/trace" | tail -50
```

### Retry Failed Pipeline
```bash
curl -s --request POST --header "PRIVATE-TOKEN: <GITLAB_API_TOKEN>" \
  "https://gitlab.allo.net.ua/api/v4/projects/52/pipelines/PIPELINE_ID/retry"
```

### List Merge Requests
```bash
# Open MRs for current user
curl -s --header "PRIVATE-TOKEN: <GITLAB_API_TOKEN>" \
  "https://gitlab.allo.net.ua/api/v4/projects/52/merge_requests?state=opened&author_username=<GITLAB_USERNAME>"
```

### Get Specific Merge Request
```bash
curl -s --header "PRIVATE-TOKEN: <GITLAB_API_TOKEN>" \
  "https://gitlab.allo.net.ua/api/v4/projects/52/merge_requests/MR_IID"
```

### Check MR Pipeline Status
```bash
# Get MR details including pipeline
curl -s --header "PRIVATE-TOKEN: <GITLAB_API_TOKEN>" \
  "https://gitlab.allo.net.ua/api/v4/projects/52/merge_requests/MR_IID/pipelines"
```

### Browser Access (Playwright)
GitLab credentials are DIFFERENT from Jira. Use API token for programmatic access.
GitLab login: NOT `office-oc28:<JIRA_PASSWORD>` (those are Jira-only credentials).

---

## Common Workflows

### 1. Check status of my active work
1. Query Jira for "In Progress" and "Comment" tasks
2. For each task with a branch, check GitLab pipeline status
3. Report summary

### 2. Verify a branch after push
1. `git log --oneline -3` to confirm commits
2. Check GitLab pipeline via API
3. If failed - get job logs to diagnose
4. If runner_system_failure - retry pipeline

### 3. Post-code: create MR + update Jira
1. Commit & push branch
2. Create GitLab MR via API with Ukrainian description:
   ```
   http://jira.nautilus.allo.ua/browse/ALLOWEB-XXX

   # general

   <Опис змін українською>

   # testing

   <Інструкції для QA українською>
   ```
3. Update Jira ticket description — prepend MR link on the first line:
   ```
   *[https://gitlab.allo.net.ua/alloua/catalog-service/-/merge_requests/XX]*
   ```
   Use `PUT /rest/api/2/issue/ALLOWEB-XXX` with updated `description` field (MR link + original text).

### 4. Full endpoint testing
1. Read `config/packages/nelmio_api_doc.yaml` for all endpoints
2. Test each with curl against `http://localhost:8080`
3. Test happy path + error cases (404, 409, 422, etc.)

---

## Parsing API Responses

Jira and GitLab return JSON. Use `python3 -m json.tool` for formatting or inline python for extraction:

```bash
# Parse Jira issues into table
curl -s -u <JIRA_LOGIN>:<JIRA_PASSWORD> "URL" | python3 -c "
import json, sys
data = json.load(sys.stdin)
for issue in data['issues']:
    f = issue['fields']
    print(f\"{issue['key']:15s} {f['status']['name']:20s} {f['summary']}\")
"
```
