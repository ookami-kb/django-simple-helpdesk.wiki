Entry point to API is /helpdesk/api/

## /states.json

Lists all available states.

Permission required: `helpdesk.view_tickets`

Methods: GET

```json
[
    {
        "machine_name": "open",
        "title": "Open",
        "resolved": false
    },
    {
        "machine_name": "resolved",
        "title": "Resolved",
        "resolved": true
    }
]
```

## /assignees.json

Lists all available assignees.

Permission required: `helpdesk.view_tickets`

Methods: GET

```json
[
    {
        "id": 1,
        "first_name": "Test",
        "last_name": "Assignee",
        "tickets_count": 0,
        "full_name": "Test Assignee"
    }
]
```

## /tickets.json

Lists all tickets. Filters can be applied.

Permission required: `helpdesk.view_tickets`

If current user has permission `helpdesk.view_all_tickets` he can filter tickets by assignee. Otherwise only tickets assigned to current user are shown.

Methods: GET

```json
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "title": "Test",
            "state": {
                "machine_name": "open",
                "title": "Open",
                "resolved": false
            },
            "priority": 1,
            "customer": "test@example.com",
            "created": "2016-04-22T17:16:13.590203Z",
            "updated": "2016-04-22T17:16:13.590247Z",
            "customer_name": "Unregistered user",
            "assignee": {
                "id": 1,
                "first_name": "Test",
                "last_name": "Assignee"
            }
        }
    ]
}
```

### Filters

#### ?state=[open|fixed|...]

Filters tickets by state machine name.

#### ?assignee=[me|_user_id_]

Filter tickets by assignee. `helpdesk.view_all_tickets` permission is required, otherwise only tickets assigned to current user will be shown and this filter doesn't matter.

### ?search=[...]

Filter tickets that contain current phrase. Searches in title and body. If user has permission `helpdesk.view_all_tickets`, searches also in customer email.

## /tickets/:id.json

Shows information for ticket with id :id. If user has permission `helpdesk.view_all_tickets` he can view any ticket. Otherwise he can view only tickets assigned to himself or 404 error will be thrown.

Methods: GET

```json
{
    "id": 1,
    "title": "Test",
    "state": {
        "machine_name": "open",
        "title": "Open",
        "resolved": false
    },
    "priority": 1,
    "customer": "test@example.com",
    "created": "2016-04-22T17:16:13.590203Z",
    "updated": "2016-04-22T17:16:13.590247Z",
    "customer_name": "Unregistered user",
    "assignee": {
        "id": 1,
        "first_name": "Test",
        "last_name": "Assignee"
    },
    "body": "Test ticket",
    "comments": [
        {
            "id": 1,
            "created": "2016-04-22T17:28:19.164736Z",
            "body": "Test comment",
            "author": {
                "id": 1,
                "first_name": "Test",
                "last_name": "Assignee"
            },
            "internal": false,
            "notified": true
        }
    ]
}
```