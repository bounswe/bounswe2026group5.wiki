<!-- Generator: Widdershins v4.0.1 -->
<h1 id="neighborship-app-api">Neighborship App API v1.0.0</h1>

> Scroll down for code samples, example requests and responses. Select a language for code samples from the tabs above or the mobile navigation menu.

Neighborship App API Documentation

# Authentication

- HTTP Authentication, scheme: bearer 


## Table of Contents

- [Admin](#neighborship-app-api-admin)
  - [GET /api/auth/admin/reports/](#opIdauth_admin_reports_retrieve)
  - [PATCH /api/auth/admin/reports/{report_id}/](#opIdauth_admin_reports_partial_update)
  - [GET /api/auth/admin/users/](#opIdauth_admin_users_retrieve)
  - [PUT /api/auth/admin/users/{user_id}/](#opIdauth_admin_users_update)
  - [PATCH /api/auth/admin/users/{user_id}/](#opIdauth_admin_users_partial_update)
- [Auth](#neighborship-app-api-auth)
  - [POST /api/auth/forgot-password/](#opIdauth_forgot_password_create)
  - [POST /api/auth/google/](#opIdauth_google_create)
  - [POST /api/auth/login/](#opIdauth_login_create)
  - [POST /api/auth/logout/](#opIdauth_logout_create)
  - [GET /api/auth/me/](#opIdauth_me_retrieve)
  - [PATCH /api/auth/me/role/](#opIdauth_me_role_partial_update)
  - [POST /api/auth/register/](#opIdauth_register_create)
  - [POST /api/auth/resend-verification/](#opIdauth_resend_verification_create)
  - [POST /api/auth/reset-password/](#opIdauth_reset_password_create)
  - [POST /api/auth/token/refresh/](#opIdauth_token_refresh_create)
  - [GET /api/auth/verify-email/](#opIdauth_verify_email_retrieve)
- [Reports](#neighborship-app-api-reports)
  - [POST /api/auth/reports/](#opIdauth_reports_create)
- [Mentorship](#neighborship-app-api-mentorship)
  - [POST /api/mentorship/matches/{match_id}/deactivate/](#opIdmentorship_matches_deactivate_create)
  - [GET /api/mentorship/matches/{match_id}/feedback/](#opIdmentorship_matches_feedback_list)
  - [POST /api/mentorship/matches/{match_id}/feedback/](#opIdmentorship_matches_feedback_create)
  - [DELETE /api/mentorship/matches/{match_id}/feedback/](#opIdmentorship_matches_feedback_destroy)
  - [GET /api/mentorship/matches/{match_id}/journey/](#opIdmentorship_matches_journey_retrieve)
  - [GET /api/mentorship/matches/{match_id}/journey/events/](#opIdmentorship_matches_journey_events_retrieve)
  - [POST /api/mentorship/matches/{match_id}/journey/events/](#opIdmentorship_matches_journey_events_create)
  - [PATCH /api/mentorship/matches/{match_id}/journey/events/{event_id}/](#opIdmentorship_matches_journey_events_partial_update)
  - [DELETE /api/mentorship/matches/{match_id}/journey/events/{event_id}/](#opIdmentorship_matches_journey_events_destroy)
  - [GET /api/mentorship/matches/me/](#opIdmentorship_matches_me_list)
  - [GET /api/mentorship/meeting-sessions/me/](#opIdmentorship_meeting_sessions_me_list)
  - [POST /api/mentorship/requests/](#opIdmentorship_requests_create)
  - [POST /api/mentorship/requests/{request_id}/respond/](#opIdmentorship_requests_respond_create)
  - [GET /api/mentorship/requests/me/](#opIdmentorship_requests_me_list)
  - [POST /api/mentorship/sessions/{session_id}/cancel/](#opIdmentorship_sessions_cancel_create)
  - [POST /api/mentorship/sessions/{session_id}/reschedule/](#opIdmentorship_sessions_reschedule_create)
- [Messages](#neighborship-app-api-messages)
  - [POST /api/messages/{message_id}/report/](#opIdmessages_report_create)
  - [GET /api/messages/conversations/](#opIdmessages_conversations_list)
  - [GET /api/messages/conversations/{conversation_id}/](#opIdmessages_conversation_messages_list)
  - [POST /api/messages/conversations/{conversation_id}/](#opIdmessages_conversations_create)
  - [POST /api/messages/conversations/{conversation_id}/mark-read/](#opIdmessages_mark_read)
- [Notifications](#neighborship-app-api-notifications)
  - [GET /api/notifications/](#opIdnotifications_list)
  - [PUT /api/notifications/{notification_id}/read/](#opIdnotifications_read_update)
  - [POST /api/notifications/fcm-token/](#opIdnotifications_fcm_token_create)
  - [POST /api/notifications/mark-all-read/](#opIdnotifications_mark_all_read_create)
- [Profiles](#neighborship-app-api-profiles)
  - [GET /api/profiles/](#opIdprofiles_public_mentor_search)
  - [GET /api/profiles/{username}/](#opIdprofiles_retrieve)
  - [GET /api/profiles/{username}/availability-slots/](#opIdprofiles_availability_slots_list)
  - [POST /api/profiles/{username}/availability-slots/{slot_id}/book/](#opIdprofiles_availability_slots_book_create)
  - [GET /api/profiles/{username}/posts/](#opIdprofiles_posts_retrieve)
  - [GET /api/profiles/{username}/rating/](#opIdprofiles_rating_retrieve)
  - [GET /api/profiles/{username}/reviews/](#opIdprofiles_public_reviews)
  - [GET /api/profiles/{username}/workshops/attendance/](#opIdprofile_user_workshop_attendance_list)
  - [GET /api/profiles/me/](#opIdprofiles_me_retrieve)
  - [PATCH /api/profiles/me/](#opIdprofiles_me_partial_update)
  - [POST /api/profiles/me/audio/](#opIdprofiles_me_audio_create)
  - [DELETE /api/profiles/me/audio/](#opIdprofiles_me_audio_destroy)
  - [GET /api/profiles/me/availability-slots/](#opIdprofiles_me_availability_slots_list)
  - [POST /api/profiles/me/availability-slots/](#opIdprofiles_me_availability_slots_create)
  - [GET /api/profiles/me/availability-slots/{slot_id}/](#opIdprofiles_me_availability_slots_retrieve)
  - [PUT /api/profiles/me/availability-slots/{slot_id}/](#opIdprofiles_me_availability_slots_update)
  - [PATCH /api/profiles/me/availability-slots/{slot_id}/](#opIdprofiles_me_availability_slots_partial_update)
  - [DELETE /api/profiles/me/availability-slots/{slot_id}/](#opIdprofiles_me_availability_slots_destroy)
  - [POST /api/profiles/me/picture/](#opIdprofiles_me_picture_create)
  - [DELETE /api/profiles/me/picture/](#opIdprofiles_me_picture_destroy)
  - [POST /api/profiles/me/posts/](#opIdprofiles_me_posts_create)
  - [PATCH /api/profiles/me/posts/{event_id}/](#opIdprofiles_me_posts_partial_update)
  - [DELETE /api/profiles/me/posts/{event_id}/](#opIdprofiles_me_posts_destroy)
  - [POST /api/profiles/me/uploads/](#opIdprofiles_me_uploads_create)
  - [PATCH /api/profiles/me/username/](#opIdprofiles_me_username_partial_update)
  - [POST /api/profiles/me/video/](#opIdprofiles_me_video_create)
  - [DELETE /api/profiles/me/video/](#opIdprofiles_me_video_destroy)
  - [GET /api/profiles/me/workshops/attendance/](#opIdprofile_me_workshop_attendance_list)
  - [GET /api/profiles/me/workshops/attendance/{workshop_id}/](#opIdprofile_me_workshop_attendance_detail_get)
  - [PATCH /api/profiles/me/workshops/attendance/{workshop_id}/](#opIdprofile_me_workshop_attendance_detail_patch)
  - [DELETE /api/profiles/me/workshops/attendance/{workshop_id}/](#opIdprofile_me_workshop_attendance_detail_delete)
  - [GET /api/profiles/me/workshops/attendance/{workshop_id}/participants/](#opIdprofile_me_workshop_attendance_participants_list)
  - [GET /api/profiles/popular/](#opIdprofiles_popular_retrieve)
  - [GET /api/profiles/recently-added/](#opIdprofiles_recently_added_retrieve)
  - [GET /api/profiles/skills/](#opIdprofiles_skills_list)
- [Community Tags](#neighborship-app-api-community-tags)
  - [GET /api/profiles/me/tags/](#opIdcommunity_tags_my_list)
  - [GET /api/profiles/tags/](#opIdcommunity_tags_list)
  - [POST /api/profiles/tags/](#opIdcommunity_tags_create)
  - [GET /api/profiles/tags/{tag_id}/](#opIdcommunity_tags_detail)
  - [PATCH /api/profiles/tags/{tag_id}/](#opIdcommunity_tags_update)
  - [DELETE /api/profiles/tags/{tag_id}/](#opIdcommunity_tags_delete)
  - [POST /api/profiles/tags/{tag_id}/join/](#opIdcommunity_tags_join)
  - [DELETE /api/profiles/tags/{tag_id}/leave/](#opIdcommunity_tags_leave)
  - [GET /api/profiles/tags/{tag_id}/members/](#opIdcommunity_tags_members_list)
  - [GET /api/profiles/tags/{tag_id}/posts/](#opIdcommunity_tag_posts_list)
  - [POST /api/profiles/tags/{tag_id}/posts/](#opIdcommunity_tag_posts_create)
  - [PATCH /api/profiles/tags/{tag_id}/posts/{event_id}/](#opIdcommunity_tag_posts_update)
  - [DELETE /api/profiles/tags/{tag_id}/posts/{event_id}/](#opIdcommunity_tag_posts_delete)
  - [GET /api/profiles/tags/{tag_id}/taggable-users/](#opIdcommunity_tag_taggable_users_list)
  - [GET /api/profiles/tags/{tag_id}/workshops/](#opIdcommunity_tag_workshops_list)
  - [POST /api/profiles/tags/{tag_id}/workshops/](#opIdcommunity_tag_workshops_create)
  - [GET /api/profiles/tags/{tag_id}/workshops/{workshop_id}/](#opIdcommunity_tag_workshop_detail_retrieve)
  - [PATCH /api/profiles/tags/{tag_id}/workshops/{workshop_id}/](#opIdcommunity_tag_workshop_detail_update)
  - [DELETE /api/profiles/tags/{tag_id}/workshops/{workshop_id}/](#opIdcommunity_tag_workshop_detail_delete)
  - [POST /api/profiles/tags/{tag_id}/workshops/{workshop_id}/join/](#opIdcommunity_tag_workshop_join)
  - [POST /api/profiles/tags/{tag_id}/workshops/{workshop_id}/leave/](#opIdcommunity_tag_workshop_leave)
  - [GET /api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/](#opIdcommunity_tag_workshop_participants_list)
  - [GET /api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/](#opIdcommunity_tag_workshop_my_participation_get)
  - [PATCH /api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/](#opIdcommunity_tag_workshop_my_participation_patch)
  - [GET /api/profiles/tags/popular/](#opIdcommunity_tags_popular)



<h1 id="neighborship-app-api-admin">Admin</h1>

## GET /api/auth/admin/reports/

<a id="opIdauth_admin_reports_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/auth/admin/reports/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/auth/admin/reports/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/admin/reports/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/auth/admin/reports/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/auth/admin/reports/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/auth/admin/reports/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/admin/reports/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/auth/admin/reports/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Admin only: list all reports. Filterable by ?status=OPEN.

<h3 id="auth_admin_reports_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of reports.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Admin access required.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PATCH /api/auth/admin/reports/{report_id}/

<a id="opIdauth_admin_reports_partial_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/auth/admin/reports/{report_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/auth/admin/reports/{report_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "status": "OPEN",
  "resolution_note": ""
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/admin/reports/{report_id}/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/auth/admin/reports/{report_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/auth/admin/reports/{report_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/auth/admin/reports/{report_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/admin/reports/{report_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/auth/admin/reports/{report_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Admin only: update a report's status and resolution note.

> Body parameter

```json
{
  "status": "OPEN",
  "resolution_note": ""
}
```

```yaml
status: OPEN
resolution_note: ""

```

<h3 id="auth_admin_reports_partial_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|report_id|path|string(uuid)|true|none|
|body|body|[PatchedReportResolve](#schemapatchedreportresolve)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "submitted_by": {
    "property1": null,
    "property2": null
  },
  "reported_user": {
    "property1": null,
    "property2": null
  },
  "reason": "string",
  "description": "string",
  "status": "string",
  "resolution_note": "string",
  "resolved_by": {
    "property1": null,
    "property2": null
  },
  "created_at": "2019-08-24T14:15:22Z",
  "resolved_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="auth_admin_reports_partial_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ReportList](#schemareportlist)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Admin access required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Report not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/auth/admin/users/

<a id="opIdauth_admin_users_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/auth/admin/users/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/auth/admin/users/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/admin/users/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/auth/admin/users/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/auth/admin/users/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/auth/admin/users/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/admin/users/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/auth/admin/users/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Admin only: list all users and their roles.

<h3 id="auth_admin_users_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of all users (admin only).|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Admin access required.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PUT /api/auth/admin/users/{user_id}/

<a id="opIdauth_admin_users_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT /api/auth/admin/users/{user_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PUT /api/auth/admin/users/{user_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "is_banned": true
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/admin/users/{user_id}/',
{
  method: 'PUT',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.put '/api/auth/admin/users/{user_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.put('/api/auth/admin/users/{user_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PUT','/api/auth/admin/users/{user_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/admin/users/{user_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PUT");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PUT", "/api/auth/admin/users/{user_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Admin only: update a user's ban status.

> Body parameter

```json
{
  "is_banned": true
}
```

```yaml
is_banned: true

```

<h3 id="auth_admin_users_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|user_id|path|string(uuid)|true|none|
|body|body|[AdminUserUpdate](#schemaadminuserupdate)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "email": "user@example.com",
  "username": "string",
  "display_name": "string",
  "picture_url": "string",
  "role": "GUEST",
  "auth_provider": "LOCAL",
  "app_usage_mode": "MENTEE",
  "is_active": true,
  "is_email_verified": true,
  "created_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="auth_admin_users_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[UserResponse](#schemauserresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Admin access required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|User not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PATCH /api/auth/admin/users/{user_id}/

<a id="opIdauth_admin_users_partial_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/auth/admin/users/{user_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/auth/admin/users/{user_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "is_banned": true
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/admin/users/{user_id}/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/auth/admin/users/{user_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/auth/admin/users/{user_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/auth/admin/users/{user_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/admin/users/{user_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/auth/admin/users/{user_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Admin only: update a user's ban status.

> Body parameter

```json
{
  "is_banned": true
}
```

```yaml
is_banned: true

```

<h3 id="auth_admin_users_partial_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|user_id|path|string(uuid)|true|none|
|body|body|[PatchedAdminUserUpdate](#schemapatchedadminuserupdate)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "email": "user@example.com",
  "username": "string",
  "display_name": "string",
  "picture_url": "string",
  "role": "GUEST",
  "auth_provider": "LOCAL",
  "app_usage_mode": "MENTEE",
  "is_active": true,
  "is_email_verified": true,
  "created_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="auth_admin_users_partial_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[UserResponse](#schemauserresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Admin access required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|User not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="neighborship-app-api-auth">Auth</h1>

## POST /api/auth/forgot-password/

<a id="opIdauth_forgot_password_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/forgot-password/ \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/auth/forgot-password/ HTTP/1.1

Content-Type: application/json

```

```javascript
const inputBody = '{
  "email": "user@example.com"
}';
const headers = {
  'Content-Type':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/forgot-password/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/auth/forgot-password/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/auth/forgot-password/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/forgot-password/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/forgot-password/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/forgot-password/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Request a password reset link. Always returns a generic success response, regardless of whether the email matches an account, to avoid user enumeration.

> Body parameter

```json
{
  "email": "user@example.com"
}
```

```yaml
email: user@example.com

```

<h3 id="auth_forgot_password_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ForgotPassword](#schemaforgotpassword)|true|none|

<h3 id="auth_forgot_password_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Generic acknowledgement (no account enumeration).|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## POST /api/auth/google/

<a id="opIdauth_google_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/google/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/auth/google/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "id_token": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/google/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/auth/google/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/auth/google/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/google/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/google/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/google/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Authenticate using a Google-issued ID token. If no account exists for the token's email, a new user and profile are created automatically. Returns JWT tokens.

> Body parameter

```json
{
  "id_token": "string"
}
```

```yaml
id_token: string

```

<h3 id="auth_google_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[OAuthLogin](#schemaoauthlogin)|true|none|

> Example responses

> 200 Response

```json
{
  "access_token": "string",
  "refresh_token": "string",
  "user": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "email": "user@example.com",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "role": "GUEST",
    "auth_provider": "LOCAL",
    "app_usage_mode": "MENTEE",
    "is_active": true,
    "is_email_verified": true,
    "created_at": "2019-08-24T14:15:22Z"
  }
}
```

<h3 id="auth_google_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[AuthResponse](#schemaauthresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid or expired token.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## POST /api/auth/login/

<a id="opIdauth_login_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/login/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/auth/login/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "email": "user@example.com",
  "password": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/login/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/auth/login/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/auth/login/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/login/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/login/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/login/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Authenticate an existing local account and return JWT tokens.

> Body parameter

```json
{
  "email": "user@example.com",
  "password": "string"
}
```

```yaml
email: user@example.com
password: string

```

<h3 id="auth_login_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Login](#schemalogin)|true|none|

> Example responses

> 200 Response

```json
{
  "access_token": "string",
  "refresh_token": "string",
  "user": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "email": "user@example.com",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "role": "GUEST",
    "auth_provider": "LOCAL",
    "app_usage_mode": "MENTEE",
    "is_active": true,
    "is_email_verified": true,
    "created_at": "2019-08-24T14:15:22Z"
  }
}
```

<h3 id="auth_login_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[AuthResponse](#schemaauthresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## POST /api/auth/logout/

<a id="opIdauth_logout_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/logout/ \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/auth/logout/ HTTP/1.1

Content-Type: application/json

```

```javascript
const inputBody = '{
  "refresh_token": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/logout/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/auth/logout/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/auth/logout/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/logout/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/logout/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/logout/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Logout by blacklisting the provided refresh token.

> Body parameter

```json
{
  "refresh_token": "string"
}
```

```yaml
refresh_token: string

```

<h3 id="auth_logout_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Logout](#schemalogout)|true|none|

<h3 id="auth_logout_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|205|[Reset Content](https://tools.ietf.org/html/rfc7231#section-6.3.6)|Logout successful.|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Account banned.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/auth/me/

<a id="opIdauth_me_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/auth/me/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/auth/me/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/me/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/auth/me/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/auth/me/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/auth/me/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/me/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/auth/me/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Get authenticated user details from the canonical `/api/auth/me/` route.

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "email": "user@example.com",
  "username": "string",
  "display_name": "string",
  "picture_url": "string",
  "role": "GUEST",
  "auth_provider": "LOCAL",
  "app_usage_mode": "MENTEE",
  "is_active": true,
  "is_email_verified": true,
  "created_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="auth_me_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[UserResponse](#schemauserresponse)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Account banned.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PATCH /api/auth/me/role/

<a id="opIdauth_me_role_partial_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/auth/me/role/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/auth/me/role/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "app_usage_mode": "MENTEE"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/me/role/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/auth/me/role/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/auth/me/role/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/auth/me/role/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/me/role/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/auth/me/role/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Set app usage mode for the authenticated user. Role can be assigned once and cannot be switched after assignment.

> Body parameter

```json
{
  "app_usage_mode": "MENTEE"
}
```

```yaml
app_usage_mode: MENTEE

```

<h3 id="auth_me_role_partial_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[PatchedUserAppUsageModeUpdate](#schemapatcheduserappusagemodeupdate)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "email": "user@example.com",
  "username": "string",
  "display_name": "string",
  "picture_url": "string",
  "role": "GUEST",
  "auth_provider": "LOCAL",
  "app_usage_mode": "MENTEE",
  "is_active": true,
  "is_email_verified": true,
  "created_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="auth_me_role_partial_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[UserResponse](#schemauserresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/auth/register/

<a id="opIdauth_register_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/register/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/auth/register/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "email": "user@example.com",
  "password": "stringst",
  "confirm_password": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  }
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/register/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/auth/register/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/auth/register/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/register/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/register/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/register/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Register a new local user account and return JWT tokens.

> Body parameter

```json
{
  "email": "user@example.com",
  "password": "stringst",
  "confirm_password": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  }
}
```

```yaml
email: user@example.com
password: stringst
confirm_password: string
location:
  latitude: 0.1
  longitude: 0.1

```

<h3 id="auth_register_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Register](#schemaregister)|true|none|

> Example responses

> 201 Response

```json
{
  "access_token": "string",
  "refresh_token": "string",
  "user": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "email": "user@example.com",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "role": "GUEST",
    "auth_provider": "LOCAL",
    "app_usage_mode": "MENTEE",
    "is_active": true,
    "is_email_verified": true,
    "created_at": "2019-08-24T14:15:22Z"
  }
}
```

<h3 id="auth_register_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[AuthResponse](#schemaauthresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## POST /api/auth/resend-verification/

<a id="opIdauth_resend_verification_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/resend-verification/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/auth/resend-verification/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/resend-verification/',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/auth/resend-verification/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/auth/resend-verification/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/resend-verification/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/resend-verification/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/resend-verification/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Issue a new email-verification token for the authenticated user and send the verification link. Returns a generic success response even when the account is already verified, to avoid leaking state.

<h3 id="auth_resend_verification_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Verification email sent if the account is unverified.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Account banned.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/auth/reset-password/

<a id="opIdauth_reset_password_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/reset-password/ \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/auth/reset-password/ HTTP/1.1

Content-Type: application/json

```

```javascript
const inputBody = '{
  "token": "string",
  "new_password": "stringst",
  "confirm_password": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/reset-password/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/auth/reset-password/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/auth/reset-password/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/reset-password/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/reset-password/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/reset-password/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Reset the user's password using a token delivered via email. On success the token is invalidated and existing JWT refresh tokens for the user are blacklisted.

> Body parameter

```json
{
  "token": "string",
  "new_password": "stringst",
  "confirm_password": "string"
}
```

```yaml
token: string
new_password: stringst
confirm_password: string

```

<h3 id="auth_reset_password_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ResetPassword](#schemaresetpassword)|true|none|

<h3 id="auth_reset_password_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Password reset successful.|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid or expired token, or validation error.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## POST /api/auth/token/refresh/

<a id="opIdauth_token_refresh_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/token/refresh/ \
  -H 'Content-Type: application/json'

```

```http
POST /api/auth/token/refresh/ HTTP/1.1

Content-Type: application/json

```

```javascript
const inputBody = '{
  "refresh": "string"
}';
const headers = {
  'Content-Type':'application/json'
};

fetch('/api/auth/token/refresh/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json'
}

result = RestClient.post '/api/auth/token/refresh/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json'
}

r = requests.post('/api/auth/token/refresh/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/token/refresh/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/token/refresh/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/token/refresh/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Refresh access token using refresh token. Banned users are blocked.

> Body parameter

```json
{
  "refresh": "string"
}
```

```yaml
refresh: string

```

<h3 id="auth_token_refresh_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[BannedAwareTokenRefresh](#schemabannedawaretokenrefresh)|true|none|

<h3 id="auth_token_refresh_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Token refresh successful.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Invalid or expired refresh token.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Account banned.|None|

<aside class="success">
This operation does not require authentication
</aside>

## GET /api/auth/verify-email/

<a id="opIdauth_verify_email_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/auth/verify-email/?token=string \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/auth/verify-email/?token=string HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/verify-email/?token=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/auth/verify-email/',
  params: {
  'token' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/auth/verify-email/', params={
  'token': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/auth/verify-email/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/verify-email/?token=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/auth/verify-email/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Verify a user's email address using a token delivered via email. On success the user's `is_email_verified` flag is set and the token is invalidated.

<h3 id="auth_verify_email_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|token|query|string|true|none|

<h3 id="auth_verify_email_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Email verification successful.|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid or expired token.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

<h1 id="neighborship-app-api-reports">Reports</h1>

## POST /api/auth/reports/

<a id="opIdauth_reports_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/reports/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/auth/reports/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "reported_user_id": "f916fbd7-b6fb-4fd7-9d37-bd9182c4dbce",
  "reported_username": "string",
  "reason": "SPAM",
  "description": "",
  "related_message_id": "41c0c21c-e79c-4881-b9dd-0d57318658fa"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/auth/reports/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/auth/reports/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/auth/reports/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/reports/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/reports/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/reports/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Submit a report against another user.

> Body parameter

```json
{
  "reported_user_id": "f916fbd7-b6fb-4fd7-9d37-bd9182c4dbce",
  "reported_username": "string",
  "reason": "SPAM",
  "description": "",
  "related_message_id": "41c0c21c-e79c-4881-b9dd-0d57318658fa"
}
```

```yaml
reported_user_id: f916fbd7-b6fb-4fd7-9d37-bd9182c4dbce
reported_username: string
reason: SPAM
description: ""
related_message_id: 41c0c21c-e79c-4881-b9dd-0d57318658fa

```

<h3 id="auth_reports_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ReportCreate](#schemareportcreate)|true|none|

> Example responses

> 201 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "submitted_by": {
    "property1": null,
    "property2": null
  },
  "reported_user": {
    "property1": null,
    "property2": null
  },
  "reason": "string",
  "description": "string",
  "status": "string",
  "resolution_note": "string",
  "resolved_by": {
    "property1": null,
    "property2": null
  },
  "created_at": "2019-08-24T14:15:22Z",
  "resolved_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="auth_reports_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[ReportList](#schemareportlist)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="neighborship-app-api-mentorship">Mentorship</h1>

## POST /api/mentorship/matches/{match_id}/deactivate/

<a id="opIdmentorship_matches_deactivate_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/mentorship/matches/{match_id}/deactivate/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/mentorship/matches/{match_id}/deactivate/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/matches/{match_id}/deactivate/',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/mentorship/matches/{match_id}/deactivate/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/mentorship/matches/{match_id}/deactivate/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/mentorship/matches/{match_id}/deactivate/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/matches/{match_id}/deactivate/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/mentorship/matches/{match_id}/deactivate/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Deactivate a mentorship match, formally ending the relationship. Either the mentor or the mentee of the match may call this endpoint. The operation is idempotent: deactivating an already-inactive match returns 200.

<h3 id="mentorship_matches_deactivate_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|match_id|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "mentor": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "mentee": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "request_id": "266ea41d-adf5-480b-af50-15b940c2b846",
  "is_active": true
}
```

<h3 id="mentorship_matches_deactivate_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[Match](#schemamatch)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Caller is not a participant of this match.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Match not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/mentorship/matches/{match_id}/feedback/

<a id="opIdmentorship_matches_feedback_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/mentorship/matches/{match_id}/feedback/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/mentorship/matches/{match_id}/feedback/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/matches/{match_id}/feedback/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/mentorship/matches/{match_id}/feedback/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/mentorship/matches/{match_id}/feedback/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/mentorship/matches/{match_id}/feedback/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/matches/{match_id}/feedback/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/mentorship/matches/{match_id}/feedback/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List all feedback submitted for the given match. Only the mentor or mentee of the match can view feedback.

<h3 id="mentorship_matches_feedback_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|match_id|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
[
  {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "match": "9e05e465-5e63-4864-ac05-25377f6afb76",
    "submitted_by": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "display_name": "string",
      "picture_url": "string",
      "title": "string"
    },
    "rating": 0,
    "text": "string",
    "created_at": "2019-08-24T14:15:22Z"
  }
]
```

<h3 id="mentorship_matches_feedback_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only match participants can view feedback.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Match not found.|None|

<h3 id="mentorship_matches_feedback_list-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[Feedback](#schemafeedback)]|false|none|[Read serializer for feedback entries.]|
|» id|string(uuid)|true|read-only|none|
|» match|string(uuid)|true|read-only|none|
|» submitted_by|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|»» id|string(uuid)|true|read-only|none|
|»» username|string|true|read-only|none|
|»» display_name|string|true|read-only|none|
|»» picture_url|string|true|read-only|Return uploaded picture URL or external URL fallback.|
|»» title|string|true|read-only|none|
|» rating|integer|true|read-only|none|
|» text|string|true|read-only|none|
|» created_at|string(date-time)|true|read-only|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/mentorship/matches/{match_id}/feedback/

<a id="opIdmentorship_matches_feedback_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/mentorship/matches/{match_id}/feedback/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/mentorship/matches/{match_id}/feedback/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "rating": 1,
  "text": ""
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/matches/{match_id}/feedback/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/mentorship/matches/{match_id}/feedback/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/mentorship/matches/{match_id}/feedback/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/mentorship/matches/{match_id}/feedback/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/matches/{match_id}/feedback/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/mentorship/matches/{match_id}/feedback/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Submit feedback (rating 1–5 and optional text) for a match. Each participant (mentor and mentee) can submit feedback once. When the mentee submits, the mentor's public rating may be updated once the review count reaches a configured threshold.

> Body parameter

```json
{
  "rating": 1,
  "text": ""
}
```

```yaml
rating: 1
text: ""

```

<h3 id="mentorship_matches_feedback_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|match_id|path|string(uuid)|true|none|
|body|body|[FeedbackCreate](#schemafeedbackcreate)|true|none|

> Example responses

> 201 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "match": "9e05e465-5e63-4864-ac05-25377f6afb76",
  "submitted_by": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "rating": 0,
  "text": "string",
  "created_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="mentorship_matches_feedback_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[Feedback](#schemafeedback)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error or duplicate feedback.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only match participants can submit feedback.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Match not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## DELETE /api/mentorship/matches/{match_id}/feedback/

<a id="opIdmentorship_matches_feedback_destroy"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/mentorship/matches/{match_id}/feedback/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /api/mentorship/matches/{match_id}/feedback/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/matches/{match_id}/feedback/',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/api/mentorship/matches/{match_id}/feedback/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/api/mentorship/matches/{match_id}/feedback/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/mentorship/matches/{match_id}/feedback/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/matches/{match_id}/feedback/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/mentorship/matches/{match_id}/feedback/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Delete authenticated participant's own feedback for the given match. Deleting pre-threshold feedback removes it from pending batch counts, while deleting already visible feedback does not reduce batch visibility.

<h3 id="mentorship_matches_feedback_destroy-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|match_id|path|string(uuid)|true|none|

<h3 id="mentorship_matches_feedback_destroy-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Feedback deleted.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only match participants can delete feedback.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Match or feedback not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/mentorship/matches/{match_id}/journey/

<a id="opIdmentorship_matches_journey_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/mentorship/matches/{match_id}/journey/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/mentorship/matches/{match_id}/journey/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/matches/{match_id}/journey/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/mentorship/matches/{match_id}/journey/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/mentorship/matches/{match_id}/journey/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/mentorship/matches/{match_id}/journey/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/matches/{match_id}/journey/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/mentorship/matches/{match_id}/journey/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Return the journey timeline for a single match. The feed combines two categories of timeline event into one chronological list:

- **AGTE** (Auto-Generated Timeline Events) — materialized automatically from mentorship lifecycle changes.
- **MCTE** (Manually-Created Timeline Events) — user-authored notes that either participant can add to the shared journey log.

**Ordering:** All events are sorted newest-first by action metadata (descending by `created_at`, then `last_edited`) before pagination is applied.

**Pagination:** Use `offset` (zero-based start index, default 0) and `limit` (page size, default 50, max 200). Slicing is applied at the database level, so page boundaries are stable across calls.

**Visibility:** Journey events are private to the mentorship relationship and can only be accessed by the mentor or mentee of the match.

**Common response fields (all events):**
- `category` — `"AGTE"` or `"MCTE"`.
- `event_type` — discriminator string (see per-category lists below).
- `timestamp` — ISO 8601 UTC timestamp of the event itself (session time for session_* AGTE records).
- `created_at` — ISO 8601 UTC timestamp for when the timeline action record was created.
- `last_edited` — ISO 8601 UTC timestamp for latest update metadata. For AGTE, it is always equal to `created_at`.
- `is_editable` — `true` only for MCTE events authored by the requesting user; `false` for all AGTE events and MCTE events owned by the other participant.
- `content` — free-text body; always present for MCTE, empty string for AGTE.
- `show_on_profile` — boolean; controls whether the event appears on the author's public profile. Relevant for MCTE only.
- `author` — serialized profile summary (`id`, `full_name`, `avatar`) for MCTE events; `null` for AGTE events.
- `media_url` — optional URL for event media or visuals; can be `null`. Currently only present on MCTE events.

**AGTE event types and payloads:**
- `request_accepted` — emitted when the mentor accepts the request; payload: `request_id`, `initial_session_start_at`, `initial_session_end_at`.
- `session_scheduled` — emitted when a MeetingSession is created in SCHEDULED; payload: `session_id`, `scheduled_start_at_utc`, `scheduled_end_at_utc`.
- `session_rescheduled` — emitted when a session is moved to a new slot; payload: `session_id`, `scheduled_start_at_utc`, `scheduled_end_at_utc`.
- `session_canceled` — emitted when a session is canceled; payload adds `cancel_reason` to the standard session fields.
- `session_completed` — emitted when a session transitions to COMPLETED; payload: `session_id`, `scheduled_start_at_utc`, `scheduled_end_at_utc`.
- `mentorship_ended` — emitted when the match is deactivated; payload: `match_id`, `notification_id`.

**MCTE event types** (no structured payload; narrative is carried in `content`):
- `achievement` — a milestone or accomplishment reached during the mentorship.
- `social` — a social interaction or informal meeting between participants.
- `progress` — an incremental update on an ongoing goal or skill.

<h3 id="mentorship_matches_journey_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|limit|query|integer|false|Maximum number of items to return. Default: 50. Maximum: 200.|
|match_id|path|string(uuid)|true|none|
|offset|query|integer|false|Zero-based index of the first item to include. Default: 0.|

> Example responses

> 200 Response

```json
{
  "ordering": "desc",
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "string",
      "type": "string",
      "category": "string",
      "timestamp": "2019-08-24T14:15:22Z",
      "created_at": "2019-08-24T14:15:22Z",
      "last_edited": "2019-08-24T14:15:22Z",
      "actor_role": "string",
      "payload": null,
      "content": "",
      "media_url": "string",
      "show_on_profile": false,
      "author": {
        "property1": null,
        "property2": null
      },
      "is_editable": true
    }
  ]
}
```

<h3 id="mentorship_matches_journey_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[JourneyFeed](#schemajourneyfeed)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid offset/limit query params.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only match participants can view journey events.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Match not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/mentorship/matches/{match_id}/journey/events/

<a id="opIdmentorship_matches_journey_events_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/mentorship/matches/{match_id}/journey/events/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/mentorship/matches/{match_id}/journey/events/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/matches/{match_id}/journey/events/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/mentorship/matches/{match_id}/journey/events/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/mentorship/matches/{match_id}/journey/events/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/mentorship/matches/{match_id}/journey/events/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/matches/{match_id}/journey/events/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/mentorship/matches/{match_id}/journey/events/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List manually-created timeline events (milestones) for a match. Both the mentor and mentee can read all milestones on their match. Ordered newest-first. Optionally filter by event_type (achievement, social, progress).

<h3 id="mentorship_matches_journey_events_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|event_type|query|string|false|Filter results to a specific event type.|
|limit|query|integer|false|Maximum number of items to return. Default: 50. Maximum: 200.|
|match_id|path|string(uuid)|true|none|
|offset|query|integer|false|Zero-based index of the first item to include. Default: 0.|

#### Enumerated Values

|Parameter|Value|
|---|---|
|event_type|achievement|
|event_type|progress|
|event_type|social|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "source_id": "string",
      "event_type": "string",
      "content": "string",
      "media_url": "string",
      "timestamp": "2019-08-24T14:15:22Z",
      "created_at": "2019-08-24T14:15:22Z",
      "last_edited": "2019-08-24T14:15:22Z",
      "show_on_profile": true,
      "actor_role": "string",
      "author": {
        "property1": null,
        "property2": null
      }
    }
  ]
}
```

<h3 id="mentorship_matches_journey_events_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[MCTEFeed](#schemamctefeed)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid query parameters.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only match participants can view milestones.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Match not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/mentorship/matches/{match_id}/journey/events/

<a id="opIdmentorship_matches_journey_events_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/mentorship/matches/{match_id}/journey/events/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/mentorship/matches/{match_id}/journey/events/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "event_type": "achievement",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "show_on_profile": false
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/matches/{match_id}/journey/events/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/mentorship/matches/{match_id}/journey/events/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/mentorship/matches/{match_id}/journey/events/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/mentorship/matches/{match_id}/journey/events/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/matches/{match_id}/journey/events/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/mentorship/matches/{match_id}/journey/events/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Log a manually-created timeline event (milestone) on a match. The author is always derived from the authenticated user's profile and cannot be overridden via the request body. event_type must be one of: achievement, social, progress. `timestamp` is optional; if omitted, null, or empty, it is set to the event's creation time. If provided, it cannot be more than 1 day in the future. Optional fields include `media_url` (URL string for event media/visuals, can be null) and `show_on_profile` (boolean, default false).

> Body parameter

```json
{
  "event_type": "achievement",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "show_on_profile": false
}
```

```yaml
event_type: achievement
content: string
media_url: string
timestamp: 2019-08-24T14:15:22Z
show_on_profile: false

```

<h3 id="mentorship_matches_journey_events_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|match_id|path|string(uuid)|true|none|
|body|body|[MCTECreate](#schemamctecreate)|true|none|

> Example responses

> 201 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "source_id": "string",
  "event_type": "string",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "last_edited": "2019-08-24T14:15:22Z",
  "show_on_profile": true,
  "actor_role": "string",
  "author": {
    "property1": null,
    "property2": null
  }
}
```

<h3 id="mentorship_matches_journey_events_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[MCTEEvent](#schemamcteevent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only match participants can log milestones.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Match not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PATCH /api/mentorship/matches/{match_id}/journey/events/{event_id}/

<a id="opIdmentorship_matches_journey_events_partial_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/mentorship/matches/{match_id}/journey/events/{event_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/mentorship/matches/{match_id}/journey/events/{event_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "content": "string",
  "media_url": "string",
  "show_on_profile": true
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/matches/{match_id}/journey/events/{event_id}/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/mentorship/matches/{match_id}/journey/events/{event_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/mentorship/matches/{match_id}/journey/events/{event_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/mentorship/matches/{match_id}/journey/events/{event_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/matches/{match_id}/journey/events/{event_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/mentorship/matches/{match_id}/journey/events/{event_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Partially update a manually-created timeline event. Only 'content', 'media_url', and 'show_on_profile' may be changed. Only the original author can edit.

> Body parameter

```json
{
  "content": "string",
  "media_url": "string",
  "show_on_profile": true
}
```

```yaml
content: string
media_url: string
show_on_profile: true

```

<h3 id="mentorship_matches_journey_events_partial_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|event_id|path|string(uuid)|true|none|
|match_id|path|string(uuid)|true|none|
|body|body|[PatchedMCTEUpdate](#schemapatchedmcteupdate)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "source_id": "string",
  "event_type": "string",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "last_edited": "2019-08-24T14:15:22Z",
  "show_on_profile": true,
  "actor_role": "string",
  "author": {
    "property1": null,
    "property2": null
  }
}
```

<h3 id="mentorship_matches_journey_events_partial_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[MCTEEvent](#schemamcteevent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error or no fields provided.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only the author can edit this milestone.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Match or event not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## DELETE /api/mentorship/matches/{match_id}/journey/events/{event_id}/

<a id="opIdmentorship_matches_journey_events_destroy"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/mentorship/matches/{match_id}/journey/events/{event_id}/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /api/mentorship/matches/{match_id}/journey/events/{event_id}/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/matches/{match_id}/journey/events/{event_id}/',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/api/mentorship/matches/{match_id}/journey/events/{event_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/api/mentorship/matches/{match_id}/journey/events/{event_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/mentorship/matches/{match_id}/journey/events/{event_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/matches/{match_id}/journey/events/{event_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/mentorship/matches/{match_id}/journey/events/{event_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Soft-delete a manually-created timeline event. The event is hidden from the feed but not permanently removed. Only the original author can delete.

<h3 id="mentorship_matches_journey_events_destroy-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|event_id|path|string(uuid)|true|none|
|match_id|path|string(uuid)|true|none|

<h3 id="mentorship_matches_journey_events_destroy-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Milestone deleted.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only the author can delete this milestone.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Match or event not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/mentorship/matches/me/

<a id="opIdmentorship_matches_me_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/mentorship/matches/me/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/mentorship/matches/me/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/matches/me/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/mentorship/matches/me/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/mentorship/matches/me/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/mentorship/matches/me/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/matches/me/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/mentorship/matches/me/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List all active mentorship matches where the authenticated user is either the mentor or the mentee.

> Example responses

> 200 Response

```json
[
  {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "mentor": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "display_name": "string",
      "picture_url": "string",
      "title": "string"
    },
    "mentee": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "display_name": "string",
      "picture_url": "string",
      "title": "string"
    },
    "request_id": "266ea41d-adf5-480b-af50-15b940c2b846",
    "is_active": true
  }
]
```

<h3 id="mentorship_matches_me_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|

<h3 id="mentorship_matches_me_list-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[Match](#schemamatch)]|false|none|[Read serializer for mentorship matches.]|
|» id|string(uuid)|true|read-only|none|
|» mentor|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|»» id|string(uuid)|true|read-only|none|
|»» username|string|true|read-only|none|
|»» display_name|string|true|read-only|none|
|»» picture_url|string|true|read-only|Return uploaded picture URL or external URL fallback.|
|»» title|string|true|read-only|none|
|» mentee|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|»» id|string(uuid)|true|read-only|none|
|»» username|string|true|read-only|none|
|»» display_name|string|true|read-only|none|
|»» picture_url|string|true|read-only|Return uploaded picture URL or external URL fallback.|
|»» title|string|true|read-only|none|
|» request_id|string(uuid)|true|read-only|none|
|» is_active|boolean|true|read-only|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/mentorship/meeting-sessions/me/

<a id="opIdmentorship_meeting_sessions_me_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/mentorship/meeting-sessions/me/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/mentorship/meeting-sessions/me/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/meeting-sessions/me/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/mentorship/meeting-sessions/me/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/mentorship/meeting-sessions/me/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/mentorship/meeting-sessions/me/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/meeting-sessions/me/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/mentorship/meeting-sessions/me/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List canonical mentorship sessions for the authenticated user. Optional query params: role={mentor|mentee|all} and status={upcoming|past|scheduled|rescheduled|canceled|completed}.

> Example responses

> 200 Response

```json
[
  {
    "session_id": "1ffd059c-17ea-40a8-8aef-70fd0307db82",
    "match_id": "89006248-1085-4089-ad02-d2cbc517e718",
    "mentor": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "display_name": "string",
      "picture_url": "string",
      "title": "string"
    },
    "mentee": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "display_name": "string",
      "picture_url": "string",
      "title": "string"
    },
    "source_slot_id": "f1564187-ea88-4e41-88b7-7fc429683d26",
    "scheduled_start_at": "string",
    "scheduled_end_at": "string",
    "status": "SCHEDULED",
    "display_status": "string",
    "my_role": "string",
    "allowed_actions": [
      "string"
    ],
    "canceled_by_role": "MENTOR",
    "cancel_reason": "string",
    "created_at": "2019-08-24T14:15:22Z",
    "updated_at": "2019-08-24T14:15:22Z"
  }
]
```

<h3 id="mentorship_meeting_sessions_me_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid query parameters.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|

<h3 id="mentorship_meeting_sessions_me_list-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[MeetingSession](#schemameetingsession)]|false|none|[Read serializer for canonical mentorship meeting sessions.]|
|» session_id|string(uuid)|true|read-only|none|
|» match_id|string(uuid)|true|read-only|none|
|» mentor|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|»» id|string(uuid)|true|read-only|none|
|»» username|string|true|read-only|none|
|»» display_name|string|true|read-only|none|
|»» picture_url|string|true|read-only|Return uploaded picture URL or external URL fallback.|
|»» title|string|true|read-only|none|
|» mentee|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|»» id|string(uuid)|true|read-only|none|
|»» username|string|true|read-only|none|
|»» display_name|string|true|read-only|none|
|»» picture_url|string|true|read-only|Return uploaded picture URL or external URL fallback.|
|»» title|string|true|read-only|none|
|» source_slot_id|string(uuid)¦null|true|read-only|none|
|» scheduled_start_at|string|true|read-only|Return session start time in project local timezone.|
|» scheduled_end_at|string|true|read-only|Return session end time in project local timezone.|
|» status|[MeetingSessionStatusEnum](#schemameetingsessionstatusenum)|true|read-only|* `SCHEDULED` - Scheduled<br>* `RESCHEDULED` - Rescheduled<br>* `CANCELED` - Canceled<br>* `COMPLETED` - Completed|
|» display_status|string|true|read-only|Return computed status including implicit completion for past sessions.|
|» my_role|string|true|read-only|Return the authenticated caller role for this session.|
|» allowed_actions|[string]|true|read-only|Return allowed actions for the authenticated caller.|
|» canceled_by_role|[CanceledByRoleEnum](#schemacanceledbyroleenum)|true|read-only|* `MENTOR` - Mentor<br>* `MENTEE` - Mentee|
|» cancel_reason|string|true|read-only|none|
|» created_at|string(date-time)|true|read-only|none|
|» updated_at|string(date-time)|true|read-only|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|SCHEDULED|
|status|RESCHEDULED|
|status|CANCELED|
|status|COMPLETED|
|canceled_by_role|MENTOR|
|canceled_by_role|MENTEE|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/mentorship/requests/

<a id="opIdmentorship_requests_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/mentorship/requests/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/mentorship/requests/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "mentor_username": "string",
  "slot_id": "d523579d-6c79-4c6c-b245-75caa273f86e",
  "cover_letter": ""
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/requests/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/mentorship/requests/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/mentorship/requests/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/mentorship/requests/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/requests/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/mentorship/requests/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Send a mentorship request to a mentor by their username. The caller must have a MENTEE profile. Only one pending request per mentor is allowed at a time.

> Body parameter

```json
{
  "mentor_username": "string",
  "slot_id": "d523579d-6c79-4c6c-b245-75caa273f86e",
  "cover_letter": ""
}
```

```yaml
mentor_username: string
slot_id: d523579d-6c79-4c6c-b245-75caa273f86e
cover_letter: ""

```

<h3 id="mentorship_requests_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[MentorshipRequestCreate](#schemamentorshiprequestcreate)|true|none|

> Example responses

> 201 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "mentor": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "mentee": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "slot_id": "d523579d-6c79-4c6c-b245-75caa273f86e",
  "slot_date": "string",
  "slot_start_time": "string",
  "slot_end_time": "string",
  "status": "PENDING",
  "cover_letter": "string",
  "is_mentor_overloaded": true,
  "created_at": "2019-08-24T14:15:22Z",
  "responded_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="mentorship_requests_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[MentorshipRequest](#schemamentorshiprequest)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error or duplicate pending request.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Caller's profile does not support the mentee role, or the caller has not verified their email.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Caller's profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/mentorship/requests/{request_id}/respond/

<a id="opIdmentorship_requests_respond_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/mentorship/requests/{request_id}/respond/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/mentorship/requests/{request_id}/respond/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "action": "accept"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/requests/{request_id}/respond/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/mentorship/requests/{request_id}/respond/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/mentorship/requests/{request_id}/respond/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/mentorship/requests/{request_id}/respond/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/requests/{request_id}/respond/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/mentorship/requests/{request_id}/respond/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Accept or reject a pending mentorship request. Only the mentor targeted by the request can respond. Accepting automatically creates a Match record.

> Body parameter

```json
{
  "action": "accept"
}
```

```yaml
action: accept

```

<h3 id="mentorship_requests_respond_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|request_id|path|string(uuid)|true|none|
|body|body|[RespondToRequest](#schemarespondtorequest)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "mentor": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "mentee": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "slot_id": "d523579d-6c79-4c6c-b245-75caa273f86e",
  "slot_date": "string",
  "slot_start_time": "string",
  "slot_end_time": "string",
  "status": "PENDING",
  "cover_letter": "string",
  "is_mentor_overloaded": true,
  "created_at": "2019-08-24T14:15:22Z",
  "responded_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="mentorship_requests_respond_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[MentorshipRequest](#schemamentorshiprequest)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is not pending, or invalid action.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Caller is not the target mentor.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Request not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/mentorship/requests/me/

<a id="opIdmentorship_requests_me_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/mentorship/requests/me/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/mentorship/requests/me/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/requests/me/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/mentorship/requests/me/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/mentorship/requests/me/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/mentorship/requests/me/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/requests/me/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/mentorship/requests/me/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List all mentorship requests where the authenticated user is either the mentor or the mentee. Ordered by most recent first.

> Example responses

> 200 Response

```json
[
  {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "mentor": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "display_name": "string",
      "picture_url": "string",
      "title": "string"
    },
    "mentee": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "display_name": "string",
      "picture_url": "string",
      "title": "string"
    },
    "slot_id": "d523579d-6c79-4c6c-b245-75caa273f86e",
    "slot_date": "string",
    "slot_start_time": "string",
    "slot_end_time": "string",
    "status": "PENDING",
    "cover_letter": "string",
    "is_mentor_overloaded": true,
    "created_at": "2019-08-24T14:15:22Z",
    "responded_at": "2019-08-24T14:15:22Z"
  }
]
```

<h3 id="mentorship_requests_me_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|

<h3 id="mentorship_requests_me_list-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[MentorshipRequest](#schemamentorshiprequest)]|false|none|[Read serializer for mentorship requests.]|
|» id|string(uuid)|true|read-only|none|
|» mentor|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|»» id|string(uuid)|true|read-only|none|
|»» username|string|true|read-only|none|
|»» display_name|string|true|read-only|none|
|»» picture_url|string|true|read-only|Return uploaded picture URL or external URL fallback.|
|»» title|string|true|read-only|none|
|» mentee|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|»» id|string(uuid)|true|read-only|none|
|»» username|string|true|read-only|none|
|»» display_name|string|true|read-only|none|
|»» picture_url|string|true|read-only|Return uploaded picture URL or external URL fallback.|
|»» title|string|true|read-only|none|
|» slot_id|string(uuid)|true|read-only|none|
|» slot_date|string¦null|true|read-only|Return selected slot date in project local timezone.|
|» slot_start_time|string¦null|true|read-only|Return selected slot start time in project local timezone.|
|» slot_end_time|string¦null|true|read-only|Return selected slot end time in project local timezone.|
|» status|[MentorshipRequestStatusEnum](#schemamentorshiprequeststatusenum)|true|read-only|* `PENDING` - Pending<br>* `ACCEPTED` - Accepted<br>* `REJECTED` - Rejected|
|» cover_letter|string|true|read-only|none|
|» is_mentor_overloaded|boolean|true|read-only|Return True when the mentor has reached the active session limit.|
|» created_at|string(date-time)|true|read-only|none|
|» responded_at|string(date-time)¦null|true|read-only|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|PENDING|
|status|ACCEPTED|
|status|REJECTED|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/mentorship/sessions/{session_id}/cancel/

<a id="opIdmentorship_sessions_cancel_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/mentorship/sessions/{session_id}/cancel/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/mentorship/sessions/{session_id}/cancel/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/sessions/{session_id}/cancel/',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/mentorship/sessions/{session_id}/cancel/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/mentorship/sessions/{session_id}/cancel/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/mentorship/sessions/{session_id}/cancel/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/sessions/{session_id}/cancel/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/mentorship/sessions/{session_id}/cancel/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Cancel the booked session for an active match. Both the mentor and the mentee can cancel. The slot is freed and the match's request slot reference is cleared.

<h3 id="mentorship_sessions_cancel_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|session_id|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "mentor": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "mentee": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "slot_id": "d523579d-6c79-4c6c-b245-75caa273f86e",
  "slot_date": "string",
  "slot_start_time": "string",
  "slot_end_time": "string",
  "status": "PENDING",
  "cover_letter": "string",
  "is_mentor_overloaded": true,
  "created_at": "2019-08-24T14:15:22Z",
  "responded_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="mentorship_sessions_cancel_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[MentorshipRequest](#schemamentorshiprequest)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Session is not booked or already cancelled.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only the mentor or mentee of this match can cancel.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Match not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/mentorship/sessions/{session_id}/reschedule/

<a id="opIdmentorship_sessions_reschedule_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/mentorship/sessions/{session_id}/reschedule/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/mentorship/sessions/{session_id}/reschedule/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "new_slot_id": "b8edf5f2-7159-4e28-b148-64e4c515aab0"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/mentorship/sessions/{session_id}/reschedule/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/mentorship/sessions/{session_id}/reschedule/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/mentorship/sessions/{session_id}/reschedule/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/mentorship/sessions/{session_id}/reschedule/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mentorship/sessions/{session_id}/reschedule/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/mentorship/sessions/{session_id}/reschedule/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Reschedule the session for an active match to a new mentor availability slot. Only the mentee can reschedule. The old slot is freed and the new slot is booked atomically.

> Body parameter

```json
{
  "new_slot_id": "b8edf5f2-7159-4e28-b148-64e4c515aab0"
}
```

```yaml
new_slot_id: b8edf5f2-7159-4e28-b148-64e4c515aab0

```

<h3 id="mentorship_sessions_reschedule_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|session_id|path|string(uuid)|true|none|
|body|body|[RescheduleSession](#schemareschedulesession)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "mentor": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "mentee": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "slot_id": "d523579d-6c79-4c6c-b245-75caa273f86e",
  "slot_date": "string",
  "slot_start_time": "string",
  "slot_end_time": "string",
  "status": "PENDING",
  "cover_letter": "string",
  "is_mentor_overloaded": true,
  "created_at": "2019-08-24T14:15:22Z",
  "responded_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="mentorship_sessions_reschedule_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[MentorshipRequest](#schemamentorshiprequest)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|New slot is invalid or unavailable.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only the mentee can reschedule.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Match or new slot not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="neighborship-app-api-messages">Messages</h1>

## POST /api/messages/{message_id}/report/

<a id="opIdmessages_report_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/messages/{message_id}/report/ \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/messages/{message_id}/report/ HTTP/1.1

Content-Type: application/json

```

```javascript
const inputBody = '{
  "reported_user_id": "f916fbd7-b6fb-4fd7-9d37-bd9182c4dbce",
  "reported_username": "string",
  "reason": "SPAM",
  "description": "",
  "related_message_id": "41c0c21c-e79c-4881-b9dd-0d57318658fa"
}';
const headers = {
  'Content-Type':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/messages/{message_id}/report/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/messages/{message_id}/report/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/messages/{message_id}/report/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/messages/{message_id}/report/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/messages/{message_id}/report/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/messages/{message_id}/report/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Report a problematic message for admin review via the global Report system.

> Body parameter

```json
{
  "reported_user_id": "f916fbd7-b6fb-4fd7-9d37-bd9182c4dbce",
  "reported_username": "string",
  "reason": "SPAM",
  "description": "",
  "related_message_id": "41c0c21c-e79c-4881-b9dd-0d57318658fa"
}
```

```yaml
reported_user_id: f916fbd7-b6fb-4fd7-9d37-bd9182c4dbce
reported_username: string
reason: SPAM
description: ""
related_message_id: 41c0c21c-e79c-4881-b9dd-0d57318658fa

```

<h3 id="messages_report_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|message_id|path|string(uuid)|true|none|
|body|body|[ReportCreate](#schemareportcreate)|true|none|

<h3 id="messages_report_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Report created.|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Access denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Message not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/messages/conversations/

<a id="opIdmessages_conversations_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/messages/conversations/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/messages/conversations/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/messages/conversations/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/messages/conversations/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/messages/conversations/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/messages/conversations/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/messages/conversations/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/messages/conversations/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List all private conversations where the authenticated user is a participant.

> Example responses

> 200 Response

```json
[
  {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "match_id": "89006248-1085-4089-ad02-d2cbc517e718",
    "mentor": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "display_name": "string",
      "picture_url": "string",
      "title": "string"
    },
    "mentee": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "display_name": "string",
      "picture_url": "string",
      "title": "string"
    },
    "unread_count": 0,
    "created_at": "2019-08-24T14:15:22Z",
    "updated_at": "2019-08-24T14:15:22Z"
  }
]
```

<h3 id="messages_conversations_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|

<h3 id="messages_conversations_list-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[Conversation](#schemaconversation)]|false|none|[Serializer for private conversations tied to a mentorship match.]|
|» id|string(uuid)|true|read-only|none|
|» match_id|string(uuid)|true|read-only|none|
|» mentor|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|»» id|string(uuid)|true|read-only|none|
|»» username|string|true|read-only|none|
|»» display_name|string|true|read-only|none|
|»» picture_url|string|true|read-only|Return uploaded picture URL or external URL fallback.|
|»» title|string|true|read-only|none|
|» mentee|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|»» id|string(uuid)|true|read-only|none|
|»» username|string|true|read-only|none|
|»» display_name|string|true|read-only|none|
|»» picture_url|string|true|read-only|Return uploaded picture URL or external URL fallback.|
|»» title|string|true|read-only|none|
|» unread_count|integer|true|read-only|Return the number of unread messages for the current user in this conversation.|
|» created_at|string(date-time)|true|read-only|none|
|» updated_at|string(date-time)|true|read-only|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/messages/conversations/{conversation_id}/

<a id="opIdmessages_conversation_messages_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/messages/conversations/{conversation_id}/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/messages/conversations/{conversation_id}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/messages/conversations/{conversation_id}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/messages/conversations/{conversation_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/messages/conversations/{conversation_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/messages/conversations/{conversation_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/messages/conversations/{conversation_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/messages/conversations/{conversation_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List messages in a private conversation.Supports pagination via `page` and `pageSize` query params.

<h3 id="messages_conversation_messages_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|conversation_id|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
[
  {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "conversation_id": "cc71b11a-25cd-4c2d-9950-df2cc38e3407",
    "sender": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "display_name": "string",
      "picture_url": "string",
      "title": "string"
    },
    "body": "string",
    "attachment_url": "string",
    "original_filename": "string",
    "read_receipts": {
      "property1": null,
      "property2": null
    },
    "status_for_me": "string",
    "created_at": "2019-08-24T14:15:22Z"
  }
]
```

<h3 id="messages_conversation_messages_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Access denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Conversation not found.|None|

<h3 id="messages_conversation_messages_list-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[Message](#schemamessage)]|false|none|[Serializer for messages inside a private conversation.]|
|» id|string(uuid)|true|read-only|none|
|» conversation_id|string(uuid)|true|read-only|none|
|» sender|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|»» id|string(uuid)|true|read-only|none|
|»» username|string|true|read-only|none|
|»» display_name|string|true|read-only|none|
|»» picture_url|string|true|read-only|Return uploaded picture URL or external URL fallback.|
|»» title|string|true|read-only|none|
|» body|string|false|none|none|
|» attachment_url|string¦null|true|read-only|Return the public URL for an attached file, if present.|
|» original_filename|string¦null|true|read-only|none|
|» read_receipts|object|true|read-only|Return read receipt statuses for all users.|
|»» **additionalProperties**|any|false|none|none|
|» status_for_me|string|true|read-only|Return the status of this message for the current user.|
|» created_at|string(date-time)|true|read-only|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/messages/conversations/{conversation_id}/

<a id="opIdmessages_conversations_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/messages/conversations/{conversation_id}/ \
  -H 'Content-Type: multipart/form-data' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/messages/conversations/{conversation_id}/ HTTP/1.1

Content-Type: multipart/form-data
Accept: application/json

```

```javascript
const inputBody = '{
  "body": "string",
  "attachment": "string"
}';
const headers = {
  'Content-Type':'multipart/form-data',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/messages/conversations/{conversation_id}/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'multipart/form-data',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/messages/conversations/{conversation_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'multipart/form-data',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/messages/conversations/{conversation_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'multipart/form-data',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/messages/conversations/{conversation_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/messages/conversations/{conversation_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"multipart/form-data"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/messages/conversations/{conversation_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Send a new message in a private conversation. Supports text, file attachments, or both.

> Body parameter

```yaml
body: string
attachment: string

```

<h3 id="messages_conversations_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|conversation_id|path|string(uuid)|true|none|
|body|body|object|false|none|
|» body|body|string|false|none|
|» attachment|body|string(binary)|false|none|

> Example responses

> 201 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "conversation_id": "cc71b11a-25cd-4c2d-9950-df2cc38e3407",
  "sender": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "body": "string",
  "attachment_url": "string",
  "original_filename": "string",
  "read_receipts": {
    "property1": null,
    "property2": null
  },
  "status_for_me": "string",
  "created_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="messages_conversations_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[Message](#schemamessage)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Access denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Conversation not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/messages/conversations/{conversation_id}/mark-read/

<a id="opIdmessages_mark_read"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/messages/conversations/{conversation_id}/mark-read/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/messages/conversations/{conversation_id}/mark-read/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/messages/conversations/{conversation_id}/mark-read/',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/messages/conversations/{conversation_id}/mark-read/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/messages/conversations/{conversation_id}/mark-read/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/messages/conversations/{conversation_id}/mark-read/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/messages/conversations/{conversation_id}/mark-read/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/messages/conversations/{conversation_id}/mark-read/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Mark all messages in a private conversation as read by the authenticated user.

<h3 id="messages_mark_read-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|conversation_id|path|string(uuid)|true|none|

<h3 id="messages_mark_read-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|All messages marked as read.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Access denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Conversation not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="neighborship-app-api-notifications">Notifications</h1>

## GET /api/notifications/

<a id="opIdnotifications_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/notifications/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/notifications/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/notifications/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/notifications/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/notifications/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/notifications/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/notifications/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/notifications/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List recent notifications for the authenticated user.
Unread notifications are returned first, followed by read notifications,
with newest items first inside each group. The response is capped to the
configured notifications history limit.

**Notification Types:**
* `new_mentorship_request`: User received a mentorship request.
* `mentorship_request_rejected`: Mentorship request sent by user was rejected.
* `new_match`: Mentorship request sent by user was accepted (new match created).
* `slot_booked`: A mentee booked an availability slot.
* `session_canceled`: A session was canceled.
* `session_rescheduled`: A session was rescheduled.
* `match_deactivated`: A mentorship match was deactivated.
* `new_message`: User received a private message.
* `new_feedback_available`: User received new feedback.

> Example responses

> 200 Response

```json
[
  {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "type": "new_mentorship_request",
    "title": "string",
    "message": "string",
    "actor": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "display_name": "string",
      "picture_url": "string",
      "title": "string"
    },
    "resource_type": "string",
    "resource_id": "4d5215ed-38bb-48ed-879a-fdb9ca58522f",
    "action_url": "http://example.com",
    "extra_metadata": null,
    "is_read": true,
    "created_at": "2019-08-24T14:15:22Z"
  }
]
```

<h3 id="notifications_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|

<h3 id="notifications_list-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[Notification](#schemanotification)]|false|none|[Serializer for Notification model.]|
|» id|string(uuid)|true|read-only|none|
|» type|[TypeEnum](#schematypeenum)|true|none|* `new_mentorship_request` - New Mentorship Request<br>* `mentorship_request_rejected` - Mentorship Request Rejected<br>* `new_match` - New Match<br>* `slot_booked` - Slot Booked<br>* `session_canceled` - Session Canceled<br>* `session_rescheduled` - Session Rescheduled<br>* `match_deactivated` - Match Deactivated<br>* `new_message` - New Message<br>* `new_feedback_available` - New Feedback Available<br>* `tag_new_member` - Tag New Member<br>* `tag_description_updated` - Tag Description Updated<br>* `tag_deleted` - Tag Deleted<br>* `tag_matches_interest` - Tag Matches Interest<br>* `report_resolved` - Report Resolved<br>* `workshop_cancelled` - Workshop Cancelled<br>* `workshop_rescheduled` - Workshop Rescheduled|
|» title|string|false|none|none|
|» message|string|true|none|none|
|» actor|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|»» id|string(uuid)|true|read-only|none|
|»» username|string|true|read-only|none|
|»» display_name|string|true|read-only|none|
|»» picture_url|string|true|read-only|Return uploaded picture URL or external URL fallback.|
|»» title|string|true|read-only|none|
|» resource_type|string|false|none|none|
|» resource_id|string(uuid)¦null|false|none|none|
|» action_url|string(uri)|false|none|none|
|» extra_metadata|any|false|none|none|
|» is_read|boolean|false|none|none|
|» created_at|string(date-time)|true|read-only|none|

#### Enumerated Values

|Property|Value|
|---|---|
|type|new_mentorship_request|
|type|mentorship_request_rejected|
|type|new_match|
|type|slot_booked|
|type|session_canceled|
|type|session_rescheduled|
|type|match_deactivated|
|type|new_message|
|type|new_feedback_available|
|type|tag_new_member|
|type|tag_description_updated|
|type|tag_deleted|
|type|tag_matches_interest|
|type|report_resolved|
|type|workshop_cancelled|
|type|workshop_rescheduled|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PUT /api/notifications/{notification_id}/read/

<a id="opIdnotifications_read_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT /api/notifications/{notification_id}/read/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
PUT /api/notifications/{notification_id}/read/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/notifications/{notification_id}/read/',
{
  method: 'PUT',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.put '/api/notifications/{notification_id}/read/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.put('/api/notifications/{notification_id}/read/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PUT','/api/notifications/{notification_id}/read/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/notifications/{notification_id}/read/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PUT");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PUT", "/api/notifications/{notification_id}/read/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Mark the specified notification as read. Only the owner can mark it.

<h3 id="notifications_read_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|notification_id|path|string(uuid)|true|none|

<h3 id="notifications_read_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Notification marked as read.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Not the owner of the notification.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Notification not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/notifications/fcm-token/

<a id="opIdnotifications_fcm_token_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/notifications/fcm-token/ \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/notifications/fcm-token/ HTTP/1.1

Content-Type: application/json

```

```javascript
const inputBody = '{
  "token": "string",
  "device_type": "web"
}';
const headers = {
  'Content-Type':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/notifications/fcm-token/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/notifications/fcm-token/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/notifications/fcm-token/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/notifications/fcm-token/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/notifications/fcm-token/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/notifications/fcm-token/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Register or update an FCM token for the current user.

> Body parameter

```json
{
  "token": "string",
  "device_type": "web"
}
```

```yaml
token: string
device_type: web

```

<h3 id="notifications_fcm_token_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[FCMToken](#schemafcmtoken)|true|none|

<h3 id="notifications_fcm_token_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Token registered successfully.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/notifications/mark-all-read/

<a id="opIdnotifications_mark_all_read_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/notifications/mark-all-read/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/notifications/mark-all-read/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/notifications/mark-all-read/',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/notifications/mark-all-read/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/notifications/mark-all-read/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/notifications/mark-all-read/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/notifications/mark-all-read/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/notifications/mark-all-read/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Mark all unread notifications for the authenticated user as read.

<h3 id="notifications_mark_all_read_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|All notifications marked as read.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="neighborship-app-api-profiles">Profiles</h1>

## GET /api/profiles/

<a id="opIdprofiles_public_mentor_search"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Public listing of visible mentor profiles with optional search and filters. Supports pagination via `page` and `pageSize` query params. If `lat` and `lng` are provided without `distanceKm`, a default radius of 15km is applied.

<h3 id="profiles_public_mentor_search-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|distanceKm|query|number(float)|false|Radius in km (default 15.0 if lat/lng provided).|
|lat|query|number(float)|false|Latitude for distance filtering.|
|lng|query|number(float)|false|Longitude for distance filtering.|
|page|query|integer|false|Page number (default 1).|
|pageSize|query|integer|false|Results per page (default 6, max 50).|
|q|query|string|false|Search by name, title, bio, or skills.|
|skill|query|string|false|Filter by specific skill (comma-separated).|
|sort|query|string|false|Sort order (default: quality). 'quality' favors well-reviewed mentors; 'recent' shows newest profiles first.|
|tag|query|string|false|Filter by community tag slug or name (comma-separated).|

#### Enumerated Values

|Parameter|Value|
|---|---|
|sort|quality|
|sort|recent|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "page": 0,
  "pageSize": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "full_name": "string",
      "bio": "string",
      "picture_url": "http://example.com",
      "title": "string",
      "location": {
        "latitude": 0.1,
        "longitude": 0.1
      },
      "show_initials_only": true,
      "skills": [
        "string"
      ],
      "average_rating": "string",
      "review_count": 0,
      "total_mentee_count": 0,
      "is_overloaded": true,
      "distance_km": 0.1,
      "linkedin_url": "http://example.com",
      "audio_url": "http://example.com",
      "video_url": "http://example.com"
    }
  ]
}
```

<h3 id="profiles_public_mentor_search-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PublicMentorProfileSearchListResponse](#schemapublicmentorprofilesearchlistresponse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## GET /api/profiles/{username}/

<a id="opIdprofiles_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/{username}/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/{username}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/{username}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/{username}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/{username}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/{username}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/{username}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/{username}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Get profile by username. Returns a mentee or mentor profile shape based on the user's app usage mode. Returns profile when requester is the owner or when the profile is marked visible.

<h3 id="profiles_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|username|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "string",
  "full_name": "string",
  "title": "string",
  "bio": "string",
  "show_initials_only": true,
  "share_precise_location": true,
  "picture_url": "http://example.com",
  "skills": [
    "string"
  ],
  "average_rating": "string",
  "review_count": 0,
  "total_mentee_count": 0,
  "linkedin_url": "http://example.com",
  "audio_url": "http://example.com",
  "video_url": "http://example.com",
  "is_overloaded": true,
  "active_matches_count": 0,
  "overload_threshold": 0
}
```

<h3 id="profiles_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[MentorProfileResponse](#schemamentorprofileresponse)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## GET /api/profiles/{username}/availability-slots/

<a id="opIdprofiles_availability_slots_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/{username}/availability-slots/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/{username}/availability-slots/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/{username}/availability-slots/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/{username}/availability-slots/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/{username}/availability-slots/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/{username}/availability-slots/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/{username}/availability-slots/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/{username}/availability-slots/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List upcoming availability slots for a mentor by username.

<h3 id="profiles_availability_slots_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|username|path|string|true|none|

> Example responses

> 200 Response

```json
[
  {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "date": "2019-08-24",
    "startTime": "14:15:22Z",
    "endTime": "14:15:22Z",
    "status": "AVAILABLE",
    "bookedBy": "string",
    "bookedAt": "2019-08-24T14:15:22Z",
    "sessionId": "string",
    "created_at": "2019-08-24T14:15:22Z",
    "updated_at": "2019-08-24T14:15:22Z"
  }
]
```

<h3 id="profiles_availability_slots_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Permission denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<h3 id="profiles_availability_slots_list-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[AvailabilitySlot](#schemaavailabilityslot)]|false|none|[Read serializer for mentor availability slots.]|
|» id|string(uuid)|true|read-only|none|
|» date|string(date)|true|read-only|Return slot date in project timezone.|
|» startTime|string(time)|true|read-only|Return slot start time in project timezone.|
|» endTime|string(time)|true|read-only|Return slot end time in project timezone.|
|» status|[AvailabilitySlotStatusEnum](#schemaavailabilityslotstatusenum)|true|read-only|* `AVAILABLE` - Available<br>* `PENDING` - Pending<br>* `BOOKED` - Booked|
|» bookedBy|string|true|read-only|Return booking owner's profile username when available.|
|» bookedAt|string(date-time)|true|read-only|none|
|» sessionId|string|true|read-only|Return the ID of an active MeetingSession associated with this slot.|
|» created_at|string(date-time)|true|read-only|none|
|» updated_at|string(date-time)|true|read-only|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|AVAILABLE|
|status|PENDING|
|status|BOOKED|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/profiles/{username}/availability-slots/{slot_id}/book/

<a id="opIdprofiles_availability_slots_book_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/{username}/availability-slots/{slot_id}/book/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/{username}/availability-slots/{slot_id}/book/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/{username}/availability-slots/{slot_id}/book/',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/{username}/availability-slots/{slot_id}/book/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/{username}/availability-slots/{slot_id}/book/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/{username}/availability-slots/{slot_id}/book/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/{username}/availability-slots/{slot_id}/book/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/{username}/availability-slots/{slot_id}/book/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Book a mentor availability slot.

<h3 id="profiles_availability_slots_book_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|slot_id|path|string(uuid)|true|none|
|username|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z",
  "status": "AVAILABLE",
  "bookedBy": "string",
  "bookedAt": "2019-08-24T14:15:22Z",
  "sessionId": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="profiles_availability_slots_book_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[AvailabilitySlot](#schemaavailabilityslot)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Booking validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Permission denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Availability slot not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/{username}/posts/

<a id="opIdprofiles_posts_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/{username}/posts/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/{username}/posts/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/{username}/posts/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/{username}/posts/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/{username}/posts/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/{username}/posts/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/{username}/posts/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/{username}/posts/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Return profile posts for a username. Includes PrP posts authored by the profile, MCTE events authored by the profile where `show_on_profile=true`, and CoP events authored by the profile where `show_on_profile=true`. If the profile is private, only the owner can access this feed. Supports optional filtering by `category` and `event_type`. Results are ordered newest-first by action metadata: `created_at`, then `last_edited` as a tie-breaker. For CoP posts, `community_id`, `community_name`, `community_slug`, and `tagged_users` are returned; `community_name` and `community_slug` are resolved from the live community and fall back to snapshotted payload values if the community has been deleted. `tagged_users` is a list of `{user_id, username}` objects; usernames are snapshots captured at tag-time and fall back to the stored snapshot if a user was deleted. For MCTE posts, `mentorship_partner` is resolved from the active mentorship relation and is `null` for PrP and CoP. Deleting a mentorship cascades to its timeline events, so deleted mentorship events are not included in this feed.

<h3 id="profiles_posts_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|category|query|string|false|Filter by event category.|
|event_type|query|string|false|Filter by event type.|
|limit|query|integer|false|Maximum number of items to return. Default: 50. Maximum: 200.|
|offset|query|integer|false|Zero-based index of the first item to include. Default: 0.|
|username|path|string|true|none|

#### Enumerated Values

|Parameter|Value|
|---|---|
|category|CoP|
|category|MCTE|
|category|PrP|
|event_type|achievement|
|event_type|progress|
|event_type|social|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "source_id": "string",
      "category": "string",
      "event_type": "string",
      "content": "string",
      "media_url": "string",
      "timestamp": "2019-08-24T14:15:22Z",
      "created_at": "2019-08-24T14:15:22Z",
      "last_edited": "2019-08-24T14:15:22Z",
      "show_on_profile": true,
      "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
      "community_name": "string",
      "community_slug": "string",
      "tagged_users": [
        {
          "user_id": "a169451c-8525-4352-b8ca-070dd449a1a5",
          "username": "string"
        }
      ],
      "actor_role": "string",
      "mentorship_partner": "string",
      "author": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "http://example.com",
        "title": "string",
        "show_initials_only": true
      }
    }
  ]
}
```

<h3 id="profiles_posts_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ProfilePostFeed](#schemaprofilepostfeed)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid query parameters.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/{username}/rating/

<a id="opIdprofiles_rating_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/{username}/rating/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/{username}/rating/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/{username}/rating/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/{username}/rating/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/{username}/rating/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/{username}/rating/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/{username}/rating/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/{username}/rating/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Return the public average rating and review count for a mentor profile. The average rating is updated in batches (per the configured threshold), not on every individual review.

<h3 id="profiles_rating_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|username|path|string|true|none|

<h3 id="profiles_rating_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Public average rating data.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## GET /api/profiles/{username}/reviews/

<a id="opIdprofiles_public_reviews"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/{username}/reviews/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/{username}/reviews/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/{username}/reviews/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/{username}/reviews/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/{username}/reviews/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/{username}/reviews/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/{username}/reviews/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/{username}/reviews/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Return anonymous text reviews for a visible mentor profile. Only complete batches of reviews are exposed based on the configured rating update threshold. Supports pagination via `page` and `pageSize`.

<h3 id="profiles_public_reviews-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|username|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "page": 0,
  "pageSize": 0,
  "results": [
    {
      "rating": 0,
      "text": "string",
      "created_at": "2019-08-24T14:15:22Z"
    }
  ]
}
```

<h3 id="profiles_public_reviews-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PublicProfileReviewListResponse](#schemapublicprofilereviewlistresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid pagination params.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## GET /api/profiles/{username}/workshops/attendance/

<a id="opIdprofile_user_workshop_attendance_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/{username}/workshops/attendance/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/{username}/workshops/attendance/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/{username}/workshops/attendance/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/{username}/workshops/attendance/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/{username}/workshops/attendance/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/{username}/workshops/attendance/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/{username}/workshops/attendance/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/{username}/workshops/attendance/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List a profile user's workshop attendance. Only records where show_on_profile=true are visible to other users.

<h3 id="profile_user_workshop_attendance_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|limit|query|integer|false|Maximum number of items to return. Default: 50. Maximum: 200.|
|offset|query|integer|false|Zero-based index of the first item to include. Default: 0.|
|status|query|string|false|Filter workshop attendance by attendance status.|
|username|path|string|true|none|

#### Enumerated Values

|Parameter|Value|
|---|---|
|status|all|
|status|attended|
|status|attending|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "attending_count": 0,
  "attended_count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "workshop_id": "6ad19c29-4a41-427e-9b62-6b5397b85788",
      "workshop_title": "string",
      "workshop_description": "string",
      "workshop_status": "string",
      "workshop_scheduled_at": "2019-08-24T14:15:22Z",
      "workshop_end_at": "2019-08-24T14:15:22Z",
      "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
      "community_name": "string",
      "author": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "string",
        "title": "string"
      },
      "joined_at": "2019-08-24T14:15:22Z",
      "show_on_profile": true,
      "attendance_status": "string"
    }
  ]
}
```

<h3 id="profile_user_workshop_attendance_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[WorkshopAttendanceFeed](#schemaworkshopattendancefeed)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid query parameters.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/me/

<a id="opIdprofiles_me_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/me/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/me/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/me/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/me/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/me/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/me/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Get authenticated user's own profile using canonical `/api/profiles/me/`.

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "string",
  "display_name": "string",
  "bio": "string",
  "picture_url": "http://example.com",
  "title": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "show_initials_only": true,
  "share_precise_location": true,
  "skills": [
    "string"
  ],
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "linkedin_url": "http://example.com",
  "audio_url": "http://example.com",
  "video_url": "http://example.com"
}
```

<h3 id="profiles_me_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ProfileResponse](#schemaprofileresponse)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Account banned.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PATCH /api/profiles/me/

<a id="opIdprofiles_me_partial_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/profiles/me/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/profiles/me/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "username": "string",
  "display_name": "string",
  "bio": "string",
  "picture_url": "http://example.com",
  "title": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "share_precise_location": true,
  "show_initials_only": true,
  "skills": [
    "string"
  ],
  "linkedin_url": "http://example.com"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/profiles/me/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/profiles/me/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/profiles/me/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/profiles/me/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Partially update authenticated user's profile using `/api/profiles/me/`.

> Body parameter

```json
{
  "username": "string",
  "display_name": "string",
  "bio": "string",
  "picture_url": "http://example.com",
  "title": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "share_precise_location": true,
  "show_initials_only": true,
  "skills": [
    "string"
  ],
  "linkedin_url": "http://example.com"
}
```

```yaml
username: string
display_name: string
bio: string
picture_url: http://example.com
title: string
location:
  latitude: 0.1
  longitude: 0.1
share_precise_location: true
show_initials_only: true
skills:
  - string
linkedin_url: http://example.com

```

<h3 id="profiles_me_partial_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[PatchedProfileUpdate](#schemapatchedprofileupdate)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "string",
  "display_name": "string",
  "bio": "string",
  "picture_url": "http://example.com",
  "title": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "show_initials_only": true,
  "share_precise_location": true,
  "skills": [
    "string"
  ],
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "linkedin_url": "http://example.com",
  "audio_url": "http://example.com",
  "video_url": "http://example.com"
}
```

<h3 id="profiles_me_partial_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ProfileResponse](#schemaprofileresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Account banned.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/profiles/me/audio/

<a id="opIdprofiles_me_audio_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/me/audio/ \
  -H 'Content-Type: multipart/form-data' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/me/audio/ HTTP/1.1

Content-Type: multipart/form-data

```

```javascript
const inputBody = '{
  "audio": "string"
}';
const headers = {
  'Content-Type':'multipart/form-data',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/audio/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'multipart/form-data',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/me/audio/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'multipart/form-data',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/me/audio/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'multipart/form-data',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/me/audio/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/audio/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"multipart/form-data"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/me/audio/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Upload a profile audio for the authenticated user.

> Body parameter

```yaml
audio: string

```

<h3 id="profiles_me_audio_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|false|none|
|» audio|body|string(binary)|true|none|

<h3 id="profiles_me_audio_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Profile audio uploaded.|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## DELETE /api/profiles/me/audio/

<a id="opIdprofiles_me_audio_destroy"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/profiles/me/audio/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /api/profiles/me/audio/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/audio/',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/api/profiles/me/audio/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/api/profiles/me/audio/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/profiles/me/audio/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/audio/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/profiles/me/audio/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Remove the uploaded profile audio.

<h3 id="profiles_me_audio_destroy-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Profile audio removed.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/me/availability-slots/

<a id="opIdprofiles_me_availability_slots_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/me/availability-slots/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/me/availability-slots/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/availability-slots/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/me/availability-slots/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/me/availability-slots/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/me/availability-slots/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/availability-slots/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/me/availability-slots/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List upcoming availability slots owned by authenticated mentor via canonical `/api/profiles/me/availability-slots/`.

> Example responses

> 200 Response

```json
[
  {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "date": "2019-08-24",
    "startTime": "14:15:22Z",
    "endTime": "14:15:22Z",
    "status": "AVAILABLE",
    "bookedBy": "string",
    "bookedAt": "2019-08-24T14:15:22Z",
    "sessionId": "string",
    "created_at": "2019-08-24T14:15:22Z",
    "updated_at": "2019-08-24T14:15:22Z"
  }
]
```

<h3 id="profiles_me_availability_slots_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Permission denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<h3 id="profiles_me_availability_slots_list-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[AvailabilitySlot](#schemaavailabilityslot)]|false|none|[Read serializer for mentor availability slots.]|
|» id|string(uuid)|true|read-only|none|
|» date|string(date)|true|read-only|Return slot date in project timezone.|
|» startTime|string(time)|true|read-only|Return slot start time in project timezone.|
|» endTime|string(time)|true|read-only|Return slot end time in project timezone.|
|» status|[AvailabilitySlotStatusEnum](#schemaavailabilityslotstatusenum)|true|read-only|* `AVAILABLE` - Available<br>* `PENDING` - Pending<br>* `BOOKED` - Booked|
|» bookedBy|string|true|read-only|Return booking owner's profile username when available.|
|» bookedAt|string(date-time)|true|read-only|none|
|» sessionId|string|true|read-only|Return the ID of an active MeetingSession associated with this slot.|
|» created_at|string(date-time)|true|read-only|none|
|» updated_at|string(date-time)|true|read-only|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|AVAILABLE|
|status|PENDING|
|status|BOOKED|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/profiles/me/availability-slots/

<a id="opIdprofiles_me_availability_slots_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/me/availability-slots/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/me/availability-slots/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/availability-slots/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/me/availability-slots/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/me/availability-slots/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/me/availability-slots/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/availability-slots/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/me/availability-slots/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Create an availability slot for the authenticated mentor using canonical `/api/profiles/me/availability-slots/`.

> Body parameter

```json
{
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z"
}
```

```yaml
date: 2019-08-24
startTime: 14:15:22Z
endTime: 14:15:22Z

```

<h3 id="profiles_me_availability_slots_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[AvailabilitySlotWrite](#schemaavailabilityslotwrite)|false|none|

> Example responses

> 201 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z",
  "status": "AVAILABLE",
  "bookedBy": "string",
  "bookedAt": "2019-08-24T14:15:22Z",
  "sessionId": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="profiles_me_availability_slots_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[AvailabilitySlot](#schemaavailabilityslot)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Permission denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/me/availability-slots/{slot_id}/

<a id="opIdprofiles_me_availability_slots_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/me/availability-slots/{slot_id}/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/me/availability-slots/{slot_id}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/availability-slots/{slot_id}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/me/availability-slots/{slot_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/me/availability-slots/{slot_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/me/availability-slots/{slot_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/availability-slots/{slot_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/me/availability-slots/{slot_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Retrieve one availability slot owned by authenticated mentor.

<h3 id="profiles_me_availability_slots_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|slot_id|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z",
  "status": "AVAILABLE",
  "bookedBy": "string",
  "bookedAt": "2019-08-24T14:15:22Z",
  "sessionId": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="profiles_me_availability_slots_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[AvailabilitySlot](#schemaavailabilityslot)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Permission denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Availability slot not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PUT /api/profiles/me/availability-slots/{slot_id}/

<a id="opIdprofiles_me_availability_slots_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT /api/profiles/me/availability-slots/{slot_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PUT /api/profiles/me/availability-slots/{slot_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/availability-slots/{slot_id}/',
{
  method: 'PUT',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.put '/api/profiles/me/availability-slots/{slot_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.put('/api/profiles/me/availability-slots/{slot_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PUT','/api/profiles/me/availability-slots/{slot_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/availability-slots/{slot_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PUT");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PUT", "/api/profiles/me/availability-slots/{slot_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Replace one availability slot owned by authenticated mentor.

> Body parameter

```json
{
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z"
}
```

```yaml
date: 2019-08-24
startTime: 14:15:22Z
endTime: 14:15:22Z

```

<h3 id="profiles_me_availability_slots_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|slot_id|path|string(uuid)|true|none|
|body|body|[AvailabilitySlotWrite](#schemaavailabilityslotwrite)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z",
  "status": "AVAILABLE",
  "bookedBy": "string",
  "bookedAt": "2019-08-24T14:15:22Z",
  "sessionId": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="profiles_me_availability_slots_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[AvailabilitySlot](#schemaavailabilityslot)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Permission denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Availability slot not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PATCH /api/profiles/me/availability-slots/{slot_id}/

<a id="opIdprofiles_me_availability_slots_partial_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/profiles/me/availability-slots/{slot_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/profiles/me/availability-slots/{slot_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/availability-slots/{slot_id}/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/profiles/me/availability-slots/{slot_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/profiles/me/availability-slots/{slot_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/profiles/me/availability-slots/{slot_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/availability-slots/{slot_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/profiles/me/availability-slots/{slot_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Partially update one availability slot owned by authenticated mentor.

> Body parameter

```json
{
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z"
}
```

```yaml
date: 2019-08-24
startTime: 14:15:22Z
endTime: 14:15:22Z

```

<h3 id="profiles_me_availability_slots_partial_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|slot_id|path|string(uuid)|true|none|
|body|body|[PatchedAvailabilitySlotWrite](#schemapatchedavailabilityslotwrite)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z",
  "status": "AVAILABLE",
  "bookedBy": "string",
  "bookedAt": "2019-08-24T14:15:22Z",
  "sessionId": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="profiles_me_availability_slots_partial_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[AvailabilitySlot](#schemaavailabilityslot)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Permission denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Availability slot not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## DELETE /api/profiles/me/availability-slots/{slot_id}/

<a id="opIdprofiles_me_availability_slots_destroy"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/profiles/me/availability-slots/{slot_id}/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /api/profiles/me/availability-slots/{slot_id}/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/availability-slots/{slot_id}/',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/api/profiles/me/availability-slots/{slot_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/api/profiles/me/availability-slots/{slot_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/profiles/me/availability-slots/{slot_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/availability-slots/{slot_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/profiles/me/availability-slots/{slot_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Delete one availability slot owned by authenticated mentor.

<h3 id="profiles_me_availability_slots_destroy-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|slot_id|path|string(uuid)|true|none|

<h3 id="profiles_me_availability_slots_destroy-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Availability slot deleted.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Permission denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Availability slot not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/profiles/me/picture/

<a id="opIdprofiles_me_picture_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/me/picture/ \
  -H 'Content-Type: multipart/form-data' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/me/picture/ HTTP/1.1

Content-Type: multipart/form-data

```

```javascript
const inputBody = '{
  "picture": "string"
}';
const headers = {
  'Content-Type':'multipart/form-data',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/picture/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'multipart/form-data',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/me/picture/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'multipart/form-data',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/me/picture/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'multipart/form-data',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/me/picture/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/picture/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"multipart/form-data"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/me/picture/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Upload a profile picture for the authenticated user. The image is auto-resized to 512×512 px (longest side) and converted to JPEG. Accepts JPEG, PNG, GIF, and WebP. Maximum 5 MB.

> Body parameter

```yaml
picture: string

```

<h3 id="profiles_me_picture_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|false|none|
|» picture|body|string(binary)|true|none|

<h3 id="profiles_me_picture_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Profile picture uploaded.|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## DELETE /api/profiles/me/picture/

<a id="opIdprofiles_me_picture_destroy"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/profiles/me/picture/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /api/profiles/me/picture/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/picture/',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/api/profiles/me/picture/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/api/profiles/me/picture/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/profiles/me/picture/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/picture/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/profiles/me/picture/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Remove the uploaded profile picture. Falls back to OAuth avatar if set.

<h3 id="profiles_me_picture_destroy-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Profile picture removed.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/profiles/me/posts/

<a id="opIdprofiles_me_posts_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/me/posts/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/me/posts/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "event_type": "achievement",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/posts/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/me/posts/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/me/posts/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/me/posts/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/posts/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/me/posts/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Create a profile post (PrP) for the authenticated user. `timestamp` is optional; if omitted, null, or empty, it is set to the event's creation time. If provided, it cannot be more than 1 day in the future. `timestamp` represents event time, while `created_at` represents action time.

> Body parameter

```json
{
  "event_type": "achievement",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z"
}
```

```yaml
event_type: achievement
content: string
media_url: string
timestamp: 2019-08-24T14:15:22Z

```

<h3 id="profiles_me_posts_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[PrPCreate](#schemaprpcreate)|true|none|

> Example responses

> 201 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "source_id": "string",
  "category": "string",
  "event_type": "string",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "last_edited": "2019-08-24T14:15:22Z",
  "show_on_profile": true,
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_name": "string",
  "community_slug": "string",
  "tagged_users": [
    {
      "user_id": "a169451c-8525-4352-b8ca-070dd449a1a5",
      "username": "string"
    }
  ],
  "actor_role": "string",
  "mentorship_partner": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "http://example.com",
    "title": "string",
    "show_initials_only": true
  }
}
```

<h3 id="profiles_me_posts_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[ProfilePost](#schemaprofilepost)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PATCH /api/profiles/me/posts/{event_id}/

<a id="opIdprofiles_me_posts_partial_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/profiles/me/posts/{event_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/profiles/me/posts/{event_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "content": "string",
  "event_type": "achievement",
  "media_url": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/posts/{event_id}/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/profiles/me/posts/{event_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/profiles/me/posts/{event_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/profiles/me/posts/{event_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/posts/{event_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/profiles/me/posts/{event_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Partially update an owned profile post. Only `content`, `event_type`, and `media_url` may be changed.

> Body parameter

```json
{
  "content": "string",
  "event_type": "achievement",
  "media_url": "string"
}
```

```yaml
content: string
event_type: achievement
media_url: string

```

<h3 id="profiles_me_posts_partial_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|event_id|path|string(uuid)|true|none|
|body|body|[PatchedPrPUpdate](#schemapatchedprpupdate)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "source_id": "string",
  "category": "string",
  "event_type": "string",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "last_edited": "2019-08-24T14:15:22Z",
  "show_on_profile": true,
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_name": "string",
  "community_slug": "string",
  "tagged_users": [
    {
      "user_id": "a169451c-8525-4352-b8ca-070dd449a1a5",
      "username": "string"
    }
  ],
  "actor_role": "string",
  "mentorship_partner": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "http://example.com",
    "title": "string",
    "show_initials_only": true
  }
}
```

<h3 id="profiles_me_posts_partial_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ProfilePost](#schemaprofilepost)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error or no fields provided.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile post not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## DELETE /api/profiles/me/posts/{event_id}/

<a id="opIdprofiles_me_posts_destroy"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/profiles/me/posts/{event_id}/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /api/profiles/me/posts/{event_id}/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/posts/{event_id}/',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/api/profiles/me/posts/{event_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/api/profiles/me/posts/{event_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/profiles/me/posts/{event_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/posts/{event_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/profiles/me/posts/{event_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Soft-delete an owned profile post.

<h3 id="profiles_me_posts_destroy-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|event_id|path|string(uuid)|true|none|

<h3 id="profiles_me_posts_destroy-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Profile post deleted.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile post not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/profiles/me/uploads/

<a id="opIdprofiles_me_uploads_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/me/uploads/ \
  -H 'Content-Type: multipart/form-data' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/me/uploads/ HTTP/1.1

Content-Type: multipart/form-data

```

```javascript
const inputBody = '{
  "file": "string"
}';
const headers = {
  'Content-Type':'multipart/form-data',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/uploads/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'multipart/form-data',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/me/uploads/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'multipart/form-data',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/me/uploads/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'multipart/form-data',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/me/uploads/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/uploads/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"multipart/form-data"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/me/uploads/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Upload a media file (image or PDF) for use in posts. Images are auto-resized to 1920 px (longest side). Maximum 10 MB. Returns a public URL that can be used as `media_url` when creating or updating posts.

> Body parameter

```yaml
file: string

```

<h3 id="profiles_me_uploads_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|false|none|
|» file|body|string(binary)|true|none|

<h3 id="profiles_me_uploads_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Media file uploaded. Returns the public URL.|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PATCH /api/profiles/me/username/

<a id="opIdprofiles_me_username_partial_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/profiles/me/username/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/profiles/me/username/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "username": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/username/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/profiles/me/username/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/profiles/me/username/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/profiles/me/username/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/username/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/profiles/me/username/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Update authenticated user's username using `/api/profiles/me/username/`.

> Body parameter

```json
{
  "username": "string"
}
```

```yaml
username: string

```

<h3 id="profiles_me_username_partial_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[PatchedProfileUsernameUpdate](#schemapatchedprofileusernameupdate)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "string",
  "display_name": "string",
  "bio": "string",
  "picture_url": "http://example.com",
  "title": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "show_initials_only": true,
  "share_precise_location": true,
  "skills": [
    "string"
  ],
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "linkedin_url": "http://example.com",
  "audio_url": "http://example.com",
  "video_url": "http://example.com"
}
```

<h3 id="profiles_me_username_partial_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ProfileResponse](#schemaprofileresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Account banned.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/profiles/me/video/

<a id="opIdprofiles_me_video_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/me/video/ \
  -H 'Content-Type: multipart/form-data' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/me/video/ HTTP/1.1

Content-Type: multipart/form-data

```

```javascript
const inputBody = '{
  "video": "string"
}';
const headers = {
  'Content-Type':'multipart/form-data',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/video/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'multipart/form-data',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/me/video/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'multipart/form-data',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/me/video/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'multipart/form-data',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/me/video/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/video/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"multipart/form-data"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/me/video/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Upload a profile video for the authenticated user.

> Body parameter

```yaml
video: string

```

<h3 id="profiles_me_video_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|false|none|
|» video|body|string(binary)|true|none|

<h3 id="profiles_me_video_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Profile video uploaded.|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## DELETE /api/profiles/me/video/

<a id="opIdprofiles_me_video_destroy"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/profiles/me/video/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /api/profiles/me/video/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/video/',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/api/profiles/me/video/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/api/profiles/me/video/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/profiles/me/video/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/video/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/profiles/me/video/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Remove the uploaded profile video.

<h3 id="profiles_me_video_destroy-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Profile video removed.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/me/workshops/attendance/

<a id="opIdprofile_me_workshop_attendance_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/me/workshops/attendance/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/me/workshops/attendance/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/workshops/attendance/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/me/workshops/attendance/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/me/workshops/attendance/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/me/workshops/attendance/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/workshops/attendance/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/me/workshops/attendance/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List authenticated user's workshop attendance from profile page context. Returns both attending and attended counts and paginated results.

<h3 id="profile_me_workshop_attendance_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|limit|query|integer|false|Maximum number of items to return. Default: 50. Maximum: 200.|
|offset|query|integer|false|Zero-based index of the first item to include. Default: 0.|
|status|query|string|false|Filter workshop attendance by attendance status.|

#### Enumerated Values

|Parameter|Value|
|---|---|
|status|all|
|status|attended|
|status|attending|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "attending_count": 0,
  "attended_count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "workshop_id": "6ad19c29-4a41-427e-9b62-6b5397b85788",
      "workshop_title": "string",
      "workshop_description": "string",
      "workshop_status": "string",
      "workshop_scheduled_at": "2019-08-24T14:15:22Z",
      "workshop_end_at": "2019-08-24T14:15:22Z",
      "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
      "community_name": "string",
      "author": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "string",
        "title": "string"
      },
      "joined_at": "2019-08-24T14:15:22Z",
      "show_on_profile": true,
      "attendance_status": "string"
    }
  ]
}
```

<h3 id="profile_me_workshop_attendance_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[WorkshopAttendanceFeed](#schemaworkshopattendancefeed)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid query parameters.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/me/workshops/attendance/{workshop_id}/

<a id="opIdprofile_me_workshop_attendance_detail_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/me/workshops/attendance/{workshop_id}/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/me/workshops/attendance/{workshop_id}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/workshops/attendance/{workshop_id}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/me/workshops/attendance/{workshop_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/me/workshops/attendance/{workshop_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/me/workshops/attendance/{workshop_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/workshops/attendance/{workshop_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/me/workshops/attendance/{workshop_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Return current user's attendance row for a workshop.

<h3 id="profile_me_workshop_attendance_detail_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workshop_id|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "workshop_id": "6ad19c29-4a41-427e-9b62-6b5397b85788",
  "workshop_title": "string",
  "workshop_description": "string",
  "workshop_status": "string",
  "workshop_scheduled_at": "2019-08-24T14:15:22Z",
  "workshop_end_at": "2019-08-24T14:15:22Z",
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_name": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "joined_at": "2019-08-24T14:15:22Z",
  "show_on_profile": true,
  "attendance_status": "string"
}
```

<h3 id="profile_me_workshop_attendance_detail_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[WorkshopAttendanceItem](#schemaworkshopattendanceitem)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Attendance not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PATCH /api/profiles/me/workshops/attendance/{workshop_id}/

<a id="opIdprofile_me_workshop_attendance_detail_patch"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/profiles/me/workshops/attendance/{workshop_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/profiles/me/workshops/attendance/{workshop_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "show_on_profile": true,
  "title": "string",
  "description": "string",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 1,
  "status": "SCHEDULED"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/workshops/attendance/{workshop_id}/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/profiles/me/workshops/attendance/{workshop_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/profiles/me/workshops/attendance/{workshop_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/profiles/me/workshops/attendance/{workshop_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/workshops/attendance/{workshop_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/profiles/me/workshops/attendance/{workshop_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Update attendance visibility and (author-only) workshop fields.

> Body parameter

```json
{
  "show_on_profile": true,
  "title": "string",
  "description": "string",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 1,
  "status": "SCHEDULED"
}
```

```yaml
show_on_profile: true
title: string
description: string
scheduled_at: 2019-08-24T14:15:22Z
end_at: 2019-08-24T14:15:22Z
max_participants: 1
status: SCHEDULED

```

<h3 id="profile_me_workshop_attendance_detail_patch-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workshop_id|path|string(uuid)|true|none|
|body|body|[PatchedWorkshopAttendanceUpdate](#schemapatchedworkshopattendanceupdate)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "workshop_id": "6ad19c29-4a41-427e-9b62-6b5397b85788",
  "workshop_title": "string",
  "workshop_description": "string",
  "workshop_status": "string",
  "workshop_scheduled_at": "2019-08-24T14:15:22Z",
  "workshop_end_at": "2019-08-24T14:15:22Z",
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_name": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "joined_at": "2019-08-24T14:15:22Z",
  "show_on_profile": true,
  "attendance_status": "string"
}
```

<h3 id="profile_me_workshop_attendance_detail_patch-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[WorkshopAttendanceItem](#schemaworkshopattendanceitem)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only author can modify workshop fields.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Attendance not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## DELETE /api/profiles/me/workshops/attendance/{workshop_id}/

<a id="opIdprofile_me_workshop_attendance_detail_delete"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/profiles/me/workshops/attendance/{workshop_id}/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /api/profiles/me/workshops/attendance/{workshop_id}/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/workshops/attendance/{workshop_id}/',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/api/profiles/me/workshops/attendance/{workshop_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/api/profiles/me/workshops/attendance/{workshop_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/profiles/me/workshops/attendance/{workshop_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/workshops/attendance/{workshop_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/profiles/me/workshops/attendance/{workshop_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Cancel workshop if author, otherwise leave attendance before workshop end.

<h3 id="profile_me_workshop_attendance_detail_delete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workshop_id|path|string(uuid)|true|none|

<h3 id="profile_me_workshop_attendance_detail_delete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Attendance removed successfully.|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Cannot remove attendance after workshop end time.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Attendance not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/me/workshops/attendance/{workshop_id}/participants/

<a id="opIdprofile_me_workshop_attendance_participants_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/me/workshops/attendance/{workshop_id}/participants/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/me/workshops/attendance/{workshop_id}/participants/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/workshops/attendance/{workshop_id}/participants/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/me/workshops/attendance/{workshop_id}/participants/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/me/workshops/attendance/{workshop_id}/participants/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/me/workshops/attendance/{workshop_id}/participants/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/workshops/attendance/{workshop_id}/participants/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/me/workshops/attendance/{workshop_id}/participants/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Return participants for workshop if requester has attendance record.

<h3 id="profile_me_workshop_attendance_participants_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|limit|query|integer|false|Maximum number of items to return. Default: 50. Maximum: 200.|
|offset|query|integer|false|Zero-based index of the first item to include. Default: 0.|
|workshop_id|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "participant": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "string",
        "title": "string"
      },
      "joined_at": "2019-08-24T14:15:22Z",
      "show_on_profile": true
    }
  ]
}
```

<h3 id="profile_me_workshop_attendance_participants_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[WorkshopParticipantFeed](#schemaworkshopparticipantfeed)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid query parameters.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Attendance or workshop not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/popular/

<a id="opIdprofiles_popular_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/popular/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/popular/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/popular/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/popular/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/popular/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/popular/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/popular/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/popular/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Return the most popular visible mentor profiles, sorted by average rating descending with total mentee count as a tiebreaker. Use `limit` (1–50, default 10) to control the list size.

> Example responses

> 200 Response

```json
{
  "count": 0,
  "page": 0,
  "pageSize": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "full_name": "string",
      "bio": "string",
      "picture_url": "http://example.com",
      "title": "string",
      "location": {
        "latitude": 0.1,
        "longitude": 0.1
      },
      "show_initials_only": true,
      "skills": [
        "string"
      ],
      "average_rating": "string",
      "review_count": 0,
      "total_mentee_count": 0,
      "is_overloaded": true,
      "distance_km": 0.1,
      "linkedin_url": "http://example.com",
      "audio_url": "http://example.com",
      "video_url": "http://example.com"
    }
  ]
}
```

<h3 id="profiles_popular_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PublicMentorProfileSearchListResponse](#schemapublicmentorprofilesearchlistresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid `limit` value.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## GET /api/profiles/recently-added/

<a id="opIdprofiles_recently_added_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/recently-added/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/recently-added/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/recently-added/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/recently-added/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/recently-added/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/recently-added/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/recently-added/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/recently-added/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Return the most recently created visible mentor profiles, sorted by creation date descending. Use `limit` (1–50, default 10) to control the list size.

> Example responses

> 200 Response

```json
{
  "count": 0,
  "page": 0,
  "pageSize": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "full_name": "string",
      "bio": "string",
      "picture_url": "http://example.com",
      "title": "string",
      "location": {
        "latitude": 0.1,
        "longitude": 0.1
      },
      "show_initials_only": true,
      "skills": [
        "string"
      ],
      "average_rating": "string",
      "review_count": 0,
      "total_mentee_count": 0,
      "is_overloaded": true,
      "distance_km": 0.1,
      "linkedin_url": "http://example.com",
      "audio_url": "http://example.com",
      "video_url": "http://example.com"
    }
  ]
}
```

<h3 id="profiles_recently_added_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PublicMentorProfileSearchListResponse](#schemapublicmentorprofilesearchlistresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid `limit` value.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## GET /api/profiles/skills/

<a id="opIdprofiles_skills_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/skills/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/skills/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/skills/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/skills/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/skills/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/skills/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/skills/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/skills/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Get a list of all available skills stored in the system catalog.

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "name": "string"
  }
]
```

<h3 id="profiles_skills_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="profiles_skills_list-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[Skill](#schemaskill)]|false|none|[Read serializer for skills.]|
|» id|integer|true|read-only|none|
|» name|string|true|read-only|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

<h1 id="neighborship-app-api-community-tags">Community Tags</h1>

## GET /api/profiles/me/tags/

<a id="opIdcommunity_tags_my_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/me/tags/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/me/tags/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/me/tags/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/me/tags/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/me/tags/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/me/tags/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/me/tags/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/me/tags/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List community tags the authenticated user has joined.

> Example responses

> 200 Response

```json
[
  {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "slug": "string",
    "description": "string",
    "location": {
      "latitude": 0.1,
      "longitude": 0.1
    },
    "member_count": 0,
    "created_at": "2019-08-24T14:15:22Z"
  }
]
```

<h3 id="community_tags_my_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Profile not found.|None|

<h3 id="community_tags_my_list-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[CommunityTagList](#schemacommunitytaglist)]|false|none|[Read serializer for community tag list items.]|
|» id|string(uuid)|true|read-only|none|
|» name|string|true|read-only|none|
|» slug|string|true|read-only|none|
|» description|string|true|read-only|none|
|» location|object¦null|true|read-only|none|
|»» latitude|number(float)|false|none|none|
|»» longitude|number(float)|false|none|none|
|» member_count|integer|true|read-only|none|
|» created_at|string(date-time)|true|read-only|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/tags/

<a id="opIdcommunity_tags_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/tags/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/tags/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/tags/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/tags/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/tags/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/tags/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List all community tags, ordered by name. Supports search via `q` query param and pagination via `page`/`pageSize`.

> Example responses

> 200 Response

```json
{
  "count": 0,
  "page": 0,
  "pageSize": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "name": "string",
      "slug": "string",
      "description": "string",
      "location": {
        "latitude": 0.1,
        "longitude": 0.1
      },
      "member_count": 0,
      "created_at": "2019-08-24T14:15:22Z"
    }
  ]
}
```

<h3 id="community_tags_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[CommunityTagListResponse](#schemacommunitytaglistresponse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## POST /api/profiles/tags/

<a id="opIdcommunity_tags_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/tags/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/tags/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "name": "string",
  "description": ""
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/tags/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/tags/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/tags/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/tags/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Create a new community tag. Tag names are unique (case-insensitive).

> Body parameter

```json
{
  "name": "string",
  "description": ""
}
```

```yaml
name: string
description: ""

```

<h3 id="community_tags_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[CommunityTagCreate](#schemacommunitytagcreate)|true|none|

> Example responses

> 201 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "name": "string",
  "slug": "string",
  "description": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "member_count": 0,
  "created_by_username": "string",
  "is_member": true,
  "created_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="community_tags_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[CommunityTagDetail](#schemacommunitytagdetail)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/tags/{tag_id}/

<a id="opIdcommunity_tags_detail"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/tags/{tag_id}/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/tags/{tag_id}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/tags/{tag_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/tags/{tag_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/tags/{tag_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/tags/{tag_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Retrieve a community tag by ID, including member count and creator info.

<h3 id="community_tags_detail-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "name": "string",
  "slug": "string",
  "description": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "member_count": 0,
  "created_by_username": "string",
  "is_member": true,
  "created_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="community_tags_detail-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[CommunityTagDetail](#schemacommunitytagdetail)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## PATCH /api/profiles/tags/{tag_id}/

<a id="opIdcommunity_tags_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/profiles/tags/{tag_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/profiles/tags/{tag_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "description": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/profiles/tags/{tag_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/profiles/tags/{tag_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/profiles/tags/{tag_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/profiles/tags/{tag_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Update a community tag's description. Only the tag's creator and admins can edit. The tag name and slug are immutable; any attempt to change them is silently ignored to keep tag URLs stable.

> Body parameter

```json
{
  "description": "string"
}
```

```yaml
description: string

```

<h3 id="community_tags_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string|true|none|
|body|body|[PatchedCommunityTagUpdate](#schemapatchedcommunitytagupdate)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "name": "string",
  "slug": "string",
  "description": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "member_count": 0,
  "created_by_username": "string",
  "is_member": true,
  "created_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="community_tags_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[CommunityTagDetail](#schemacommunitytagdetail)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Permission denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## DELETE /api/profiles/tags/{tag_id}/

<a id="opIdcommunity_tags_delete"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/profiles/tags/{tag_id}/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /api/profiles/tags/{tag_id}/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/api/profiles/tags/{tag_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/api/profiles/tags/{tag_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/profiles/tags/{tag_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/profiles/tags/{tag_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Delete a community tag. Admins can delete any tag. Regular creators can only delete their own tag if it has no members.

<h3 id="community_tags_delete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string|true|none|

<h3 id="community_tags_delete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Tag deleted.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Permission denied.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/profiles/tags/{tag_id}/join/

<a id="opIdcommunity_tags_join"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/tags/{tag_id}/join/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/tags/{tag_id}/join/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/join/',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/tags/{tag_id}/join/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/tags/{tag_id}/join/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/tags/{tag_id}/join/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/join/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/tags/{tag_id}/join/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Join a community tag. Authenticated users only.

<h3 id="community_tags_join-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "tag_id": "39c8a0b3-fbe8-4801-95bf-e8a0792edf1d",
  "tag_name": "string",
  "tag_slug": "string",
  "joined": true
}
```

<h3 id="community_tags_join-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[CommunityTagMembership](#schemacommunitytagmembership)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Already a member.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## DELETE /api/profiles/tags/{tag_id}/leave/

<a id="opIdcommunity_tags_leave"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/profiles/tags/{tag_id}/leave/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /api/profiles/tags/{tag_id}/leave/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/leave/',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/api/profiles/tags/{tag_id}/leave/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/api/profiles/tags/{tag_id}/leave/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/profiles/tags/{tag_id}/leave/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/leave/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/profiles/tags/{tag_id}/leave/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Leave a community tag. Authenticated users only.

<h3 id="community_tags_leave-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "tag_id": "39c8a0b3-fbe8-4801-95bf-e8a0792edf1d",
  "tag_name": "string",
  "tag_slug": "string",
  "joined": true
}
```

<h3 id="community_tags_leave-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[CommunityTagMembership](#schemacommunitytagmembership)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Not a member.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/tags/{tag_id}/members/

<a id="opIdcommunity_tags_members_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/tags/{tag_id}/members/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/tags/{tag_id}/members/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/members/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/tags/{tag_id}/members/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/tags/{tag_id}/members/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/tags/{tag_id}/members/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/members/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/tags/{tag_id}/members/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List the profiles that have joined a given community tag, ordered by most recently joined first. Hidden profiles are excluded. Pagination via `page` and `pageSize`.

<h3 id="community_tags_members_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "page": 0,
  "pageSize": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "full_name": "string",
      "bio": "string",
      "picture_url": "http://example.com",
      "title": "string",
      "location": {
        "latitude": 0.1,
        "longitude": 0.1
      },
      "show_initials_only": true,
      "skills": [
        "string"
      ],
      "average_rating": "string",
      "review_count": 0,
      "total_mentee_count": 0,
      "is_overloaded": true,
      "distance_km": 0.1,
      "linkedin_url": "http://example.com",
      "audio_url": "http://example.com",
      "video_url": "http://example.com"
    }
  ]
}
```

<h3 id="community_tags_members_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PublicMentorProfileSearchListResponse](#schemapublicmentorprofilesearchlistresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid pagination params.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

## GET /api/profiles/tags/{tag_id}/posts/

<a id="opIdcommunity_tag_posts_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/tags/{tag_id}/posts/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/tags/{tag_id}/posts/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/posts/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/tags/{tag_id}/posts/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/tags/{tag_id}/posts/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/tags/{tag_id}/posts/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/posts/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/tags/{tag_id}/posts/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List community posts for a tag, ordered newest-first. Authenticated users can view all non-deleted posts. Supports filtering by `event_type`. Pagination via `offset` and `limit`. Each post includes a `tagged_users` array with `user_id` and `username` for any users tagged in that post.

<h3 id="community_tag_posts_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|event_type|query|string|false|Filter by event type.|
|limit|query|integer|false|Maximum number of items to return. Default: 50. Maximum: 200.|
|offset|query|integer|false|Zero-based index of the first item to include. Default: 0.|
|tag_id|path|string(uuid)|true|none|

#### Enumerated Values

|Parameter|Value|
|---|---|
|event_type|achievement|
|event_type|progress|
|event_type|social|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "source_id": "string",
      "category": "string",
      "event_type": "string",
      "content": "string",
      "media_url": "string",
      "timestamp": "2019-08-24T14:15:22Z",
      "created_at": "2019-08-24T14:15:22Z",
      "last_edited": "2019-08-24T14:15:22Z",
      "show_on_profile": true,
      "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
      "community_slug": "string",
      "author": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "http://example.com",
        "title": "string",
        "show_initials_only": true
      },
      "tagged_users": [
        {
          "property1": "string",
          "property2": "string"
        }
      ]
    }
  ]
}
```

<h3 id="community_tag_posts_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[CommunityPostFeed](#schemacommunitypostfeed)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid query parameters.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Community tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/profiles/tags/{tag_id}/posts/

<a id="opIdcommunity_tag_posts_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/tags/{tag_id}/posts/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/tags/{tag_id}/posts/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "event_type": "achievement",
  "content": "string",
  "media_url": "string",
  "show_on_profile": false,
  "timestamp": "2019-08-24T14:15:22Z",
  "tagged_users": [
    "string"
  ]
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/posts/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/tags/{tag_id}/posts/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/tags/{tag_id}/posts/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/tags/{tag_id}/posts/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/posts/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/tags/{tag_id}/posts/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Create a community post (CoP) in a tag. Requester must be a member. `show_on_profile` defaults to `false`; set to `true` to also display this post on the author's profile feed. `timestamp` is optional; defaults to creation time. 

**User Tagging** — optional `tagged_users` field accepts a list of usernames (up to `COP_MAX_TAGS`, currently 5). Only the author's active mentorship connections (bidirectional) and members of this community may be tagged. The author may not tag themselves. The response includes a `tagged_users` array with `user_id` and `username` for each tagged user (username captured as a snapshot at creation time).

> Body parameter

```json
{
  "event_type": "achievement",
  "content": "string",
  "media_url": "string",
  "show_on_profile": false,
  "timestamp": "2019-08-24T14:15:22Z",
  "tagged_users": [
    "string"
  ]
}
```

```yaml
event_type: achievement
content: string
media_url: string
show_on_profile: false
timestamp: 2019-08-24T14:15:22Z
tagged_users:
  - string

```

<h3 id="community_tag_posts_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string(uuid)|true|none|
|body|body|[CoPCreate](#schemacopcreate)|true|none|

> Example responses

> 201 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "source_id": "string",
  "category": "string",
  "event_type": "string",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "last_edited": "2019-08-24T14:15:22Z",
  "show_on_profile": true,
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_slug": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "http://example.com",
    "title": "string",
    "show_initials_only": true
  },
  "tagged_users": [
    {
      "property1": "string",
      "property2": "string"
    }
  ]
}
```

<h3 id="community_tag_posts_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[CommunityPost](#schemacommunitypost)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error. Possible causes: (1) invalid `event_type`; (2) `tagged_users` contains more than `COP_MAX_TAGS` (default 5) entries; (3) author attempted to tag themselves; (4) a tagged username is not a current mentorship connection or member of this community.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Not a member of this community.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Community tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PATCH /api/profiles/tags/{tag_id}/posts/{event_id}/

<a id="opIdcommunity_tag_posts_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/profiles/tags/{tag_id}/posts/{event_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/profiles/tags/{tag_id}/posts/{event_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "content": "string",
  "event_type": "achievement",
  "media_url": "string",
  "show_on_profile": true,
  "tagged_users": [
    "string"
  ]
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/posts/{event_id}/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/profiles/tags/{tag_id}/posts/{event_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/profiles/tags/{tag_id}/posts/{event_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/profiles/tags/{tag_id}/posts/{event_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/posts/{event_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/profiles/tags/{tag_id}/posts/{event_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Partially update a community post. Only the original author can edit. Editable fields: `content`, `event_type`, `media_url`, `show_on_profile`, `tagged_users`. 

**Updating Tags** — when `tagged_users` is provided it replaces the current tag list subject to the following rules:
- Users newly added to the list must be a current mentorship connection (bidirectional) or a current member of this community.
- Previously tagged users who are still included in the new list are accepted even if their connection/membership has since lapsed (e.g., mentorship deactivated, user left the community).
- Omitting a user from the new list removes their tag. Once removed, an untaggable user cannot be re-added.
- Omitting `tagged_users` entirely leaves existing tags unchanged.

> Body parameter

```json
{
  "content": "string",
  "event_type": "achievement",
  "media_url": "string",
  "show_on_profile": true,
  "tagged_users": [
    "string"
  ]
}
```

```yaml
content: string
event_type: achievement
media_url: string
show_on_profile: true
tagged_users:
  - string

```

<h3 id="community_tag_posts_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|event_id|path|string(uuid)|true|none|
|tag_id|path|string(uuid)|true|none|
|body|body|[PatchedCoPUpdate](#schemapatchedcopupdate)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "source_id": "string",
  "category": "string",
  "event_type": "string",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "last_edited": "2019-08-24T14:15:22Z",
  "show_on_profile": true,
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_slug": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "http://example.com",
    "title": "string",
    "show_initials_only": true
  },
  "tagged_users": [
    {
      "property1": "string",
      "property2": "string"
    }
  ]
}
```

<h3 id="community_tag_posts_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[CommunityPost](#schemacommunitypost)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error. Possible causes: (1) no editable field provided; (2) invalid `event_type`; (3) `tagged_users` contains more than `COP_MAX_TAGS` (default 5) entries; (4) author attempted to tag themselves; (5) a newly added tagged user is not a current mentorship connection or member of this community.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Post not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## DELETE /api/profiles/tags/{tag_id}/posts/{event_id}/

<a id="opIdcommunity_tag_posts_delete"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/profiles/tags/{tag_id}/posts/{event_id}/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /api/profiles/tags/{tag_id}/posts/{event_id}/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/posts/{event_id}/',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/api/profiles/tags/{tag_id}/posts/{event_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/api/profiles/tags/{tag_id}/posts/{event_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/profiles/tags/{tag_id}/posts/{event_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/posts/{event_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/profiles/tags/{tag_id}/posts/{event_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Soft-delete a community post. Only the original author can delete.

<h3 id="community_tag_posts_delete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|event_id|path|string(uuid)|true|none|
|tag_id|path|string(uuid)|true|none|

<h3 id="community_tag_posts_delete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Post deleted.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Post not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/tags/{tag_id}/taggable-users/

<a id="opIdcommunity_tag_taggable_users_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/tags/{tag_id}/taggable-users/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/tags/{tag_id}/taggable-users/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/taggable-users/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/tags/{tag_id}/taggable-users/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/tags/{tag_id}/taggable-users/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/tags/{tag_id}/taggable-users/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/taggable-users/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/tags/{tag_id}/taggable-users/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Return users the authenticated author can tag in CoP posts for this community. Includes active mentorship connections (bidirectional) and community members. The requester is excluded from results. Use `username` values from this response when sending `tagged_users` in CoP create/update payloads.

<h3 id="community_tag_taggable_users_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "results": [
    {
      "username": "string",
      "display_name": "string"
    }
  ]
}
```

<h3 id="community_tag_taggable_users_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[TaggableUsersResponse](#schemataggableusersresponse)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Not a member of this community.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Community tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/tags/{tag_id}/workshops/

<a id="opIdcommunity_tag_workshops_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/tags/{tag_id}/workshops/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/tags/{tag_id}/workshops/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/workshops/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/tags/{tag_id}/workshops/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/tags/{tag_id}/workshops/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/tags/{tag_id}/workshops/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/workshops/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/tags/{tag_id}/workshops/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List workshops for a community tag, ordered by scheduled_at (newest first). Supports filtering by status. Pagination via `offset` and `limit`.

<h3 id="community_tag_workshops_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|limit|query|integer|false|Maximum number of items to return. Default: 50. Maximum: 200.|
|offset|query|integer|false|Zero-based index of the first item to include. Default: 0.|
|status|query|string|false|Filter by workshop status.|
|tag_id|path|string(uuid)|true|none|

#### Enumerated Values

|Parameter|Value|
|---|---|
|status|CANCELLED|
|status|COMPLETED|
|status|SCHEDULED|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
      "community_name": "string",
      "author": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "string",
        "title": "string"
      },
      "title": "string",
      "description": "string",
      "scheduled_at": "2019-08-24T14:15:22Z",
      "end_at": "2019-08-24T14:15:22Z",
      "max_participants": 0,
      "participant_count": 0,
      "is_full": true,
      "status": "SCHEDULED",
      "current_user_enrolled": true,
      "created_at": "2019-08-24T14:15:22Z",
      "updated_at": "2019-08-24T14:15:22Z"
    }
  ]
}
```

<h3 id="community_tag_workshops_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[WorkshopFeed](#schemaworkshopfeed)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid query parameters.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Community tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/profiles/tags/{tag_id}/workshops/

<a id="opIdcommunity_tag_workshops_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/tags/{tag_id}/workshops/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/tags/{tag_id}/workshops/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "title": "string",
  "description": "",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 1
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/workshops/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/tags/{tag_id}/workshops/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/tags/{tag_id}/workshops/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/tags/{tag_id}/workshops/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/workshops/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/tags/{tag_id}/workshops/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Create a new workshop for a community. Only mentors who are community members can create workshops. Workshop must not conflict with author's booked availability slots.

> Body parameter

```json
{
  "title": "string",
  "description": "",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 1
}
```

```yaml
title: string
description: ""
scheduled_at: 2019-08-24T14:15:22Z
end_at: 2019-08-24T14:15:22Z
max_participants: 1

```

<h3 id="community_tag_workshops_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string(uuid)|true|none|
|body|body|[WorkshopCreate](#schemaworkshopcreate)|true|none|

> Example responses

> 201 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_name": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "title": "string",
  "description": "string",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 0,
  "participant_count": 0,
  "is_full": true,
  "participants": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "participant": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "string",
        "title": "string"
      },
      "joined_at": "2019-08-24T14:15:22Z",
      "show_on_profile": true
    }
  ],
  "status": "SCHEDULED",
  "current_user_enrolled": true,
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="community_tag_workshops_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[WorkshopDetail](#schemaworkshopdetail)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error. Possible causes: (1) not a community member; (2) not a mentor; (3) invalid scheduled time (must be ≥1 hour in future); (4) workshop conflicts with booked availability slots; (5) max_participants < 1|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication required.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Community tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/tags/{tag_id}/workshops/{workshop_id}/

<a id="opIdcommunity_tag_workshop_detail_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/tags/{tag_id}/workshops/{workshop_id}/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/tags/{tag_id}/workshops/{workshop_id}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/tags/{tag_id}/workshops/{workshop_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/tags/{tag_id}/workshops/{workshop_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/workshops/{workshop_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/tags/{tag_id}/workshops/{workshop_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Retrieve details of a specific workshop.

<h3 id="community_tag_workshop_detail_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string(uuid)|true|none|
|workshop_id|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_name": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "title": "string",
  "description": "string",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 0,
  "participant_count": 0,
  "is_full": true,
  "participants": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "participant": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "string",
        "title": "string"
      },
      "joined_at": "2019-08-24T14:15:22Z",
      "show_on_profile": true
    }
  ],
  "status": "SCHEDULED",
  "current_user_enrolled": true,
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="community_tag_workshop_detail_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[WorkshopDetail](#schemaworkshopdetail)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Workshop or community tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PATCH /api/profiles/tags/{tag_id}/workshops/{workshop_id}/

<a id="opIdcommunity_tag_workshop_detail_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/profiles/tags/{tag_id}/workshops/{workshop_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/profiles/tags/{tag_id}/workshops/{workshop_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "title": "string",
  "description": "string",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 1,
  "status": "SCHEDULED"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/profiles/tags/{tag_id}/workshops/{workshop_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/profiles/tags/{tag_id}/workshops/{workshop_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/workshops/{workshop_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/profiles/tags/{tag_id}/workshops/{workshop_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Update workshop details (author only).

> Body parameter

```json
{
  "title": "string",
  "description": "string",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 1,
  "status": "SCHEDULED"
}
```

```yaml
title: string
description: string
scheduled_at: 2019-08-24T14:15:22Z
end_at: 2019-08-24T14:15:22Z
max_participants: 1
status: SCHEDULED

```

<h3 id="community_tag_workshop_detail_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string(uuid)|true|none|
|workshop_id|path|string(uuid)|true|none|
|body|body|[PatchedWorkshopUpdate](#schemapatchedworkshopupdate)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_name": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "title": "string",
  "description": "string",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 0,
  "participant_count": 0,
  "is_full": true,
  "participants": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "participant": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "string",
        "title": "string"
      },
      "joined_at": "2019-08-24T14:15:22Z",
      "show_on_profile": true
    }
  ],
  "status": "SCHEDULED",
  "current_user_enrolled": true,
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="community_tag_workshop_detail_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[WorkshopDetail](#schemaworkshopdetail)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error or scheduling conflict.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only workshop author can update.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Workshop or community tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## DELETE /api/profiles/tags/{tag_id}/workshops/{workshop_id}/

<a id="opIdcommunity_tag_workshop_detail_delete"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/profiles/tags/{tag_id}/workshops/{workshop_id}/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /api/profiles/tags/{tag_id}/workshops/{workshop_id}/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/api/profiles/tags/{tag_id}/workshops/{workshop_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/profiles/tags/{tag_id}/workshops/{workshop_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/workshops/{workshop_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/profiles/tags/{tag_id}/workshops/{workshop_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Cancel a workshop (soft-delete, status → CANCELLED). Author only.

<h3 id="community_tag_workshop_detail_delete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string(uuid)|true|none|
|workshop_id|path|string(uuid)|true|none|

<h3 id="community_tag_workshop_detail_delete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Workshop cancelled successfully.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Only workshop author can cancel.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Workshop or community tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/profiles/tags/{tag_id}/workshops/{workshop_id}/join/

<a id="opIdcommunity_tag_workshop_join"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/tags/{tag_id}/workshops/{workshop_id}/join/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/tags/{tag_id}/workshops/{workshop_id}/join/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "show_on_profile": false
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/join/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/tags/{tag_id}/workshops/{workshop_id}/join/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/join/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/tags/{tag_id}/workshops/{workshop_id}/join/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/workshops/{workshop_id}/join/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/tags/{tag_id}/workshops/{workshop_id}/join/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Join a workshop as a participant. User must be a community member. Workshop must have available slots and not be in the past.

> Body parameter

```json
{
  "show_on_profile": false
}
```

```yaml
show_on_profile: false

```

<h3 id="community_tag_workshop_join-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string(uuid)|true|none|
|workshop_id|path|string(uuid)|true|none|
|body|body|[WorkshopParticipantCreate](#schemaworkshopparticipantcreate)|false|none|

> Example responses

> 201 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "participant": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "joined_at": "2019-08-24T14:15:22Z",
  "show_on_profile": true
}
```

<h3 id="community_tag_workshop_join-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[WorkshopParticipant](#schemaworkshopparticipant)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error. Possible causes: (1) not a community member; (2) already enrolled; (3) workshop is full; (4) workshop is in the past|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Workshop or community tag not found.|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|Workshop has reached maximum capacity.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## POST /api/profiles/tags/{tag_id}/workshops/{workshop_id}/leave/

<a id="opIdcommunity_tag_workshop_leave"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/profiles/tags/{tag_id}/workshops/{workshop_id}/leave/ \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /api/profiles/tags/{tag_id}/workshops/{workshop_id}/leave/ HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/leave/',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/api/profiles/tags/{tag_id}/workshops/{workshop_id}/leave/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/leave/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/profiles/tags/{tag_id}/workshops/{workshop_id}/leave/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/workshops/{workshop_id}/leave/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/profiles/tags/{tag_id}/workshops/{workshop_id}/leave/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Leave/withdraw from a workshop. Only allowed if workshop hasn't ended yet. Removes the participant record.

<h3 id="community_tag_workshop_leave-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string(uuid)|true|none|
|workshop_id|path|string(uuid)|true|none|

<h3 id="community_tag_workshop_leave-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Successfully left workshop.|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Validation error. Possible causes: (1) not enrolled in workshop; (2) cannot withdraw after workshop end time|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Workshop authors cannot leave participation.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Workshop or community tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/

<a id="opIdcommunity_tag_workshop_participants_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List all participants in a workshop, ordered by join time.

<h3 id="community_tag_workshop_participants_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|limit|query|integer|false|Maximum items to return. Default: 50. Maximum: 200.|
|offset|query|integer|false|Zero-based index of first item. Default: 0.|
|tag_id|path|string(uuid)|true|none|
|workshop_id|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "participant": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "string",
        "title": "string"
      },
      "joined_at": "2019-08-24T14:15:22Z",
      "show_on_profile": true
    }
  ]
}
```

<h3 id="community_tag_workshop_participants_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[WorkshopParticipantFeed](#schemaworkshopparticipantfeed)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Workshop or community tag not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/

<a id="opIdcommunity_tag_workshop_my_participation_get"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Return current user's workshop participation record.

<h3 id="community_tag_workshop_my_participation_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string(uuid)|true|none|
|workshop_id|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "participant": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "joined_at": "2019-08-24T14:15:22Z",
  "show_on_profile": true
}
```

<h3 id="community_tag_workshop_my_participation_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[WorkshopParticipant](#schemaworkshopparticipant)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Participation not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PATCH /api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/

<a id="opIdcommunity_tag_workshop_my_participation_patch"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "show_on_profile": false
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/profiles/tags/{tag_id}/workshops/{workshop_id}/participants/me/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


Update current user's workshop participation preferences.

> Body parameter

```json
{
  "show_on_profile": false
}
```

```yaml
show_on_profile: false

```

<h3 id="community_tag_workshop_my_participation_patch-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tag_id|path|string(uuid)|true|none|
|workshop_id|path|string(uuid)|true|none|
|body|body|[PatchedWorkshopParticipantCreate](#schemapatchedworkshopparticipantcreate)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "participant": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "joined_at": "2019-08-24T14:15:22Z",
  "show_on_profile": true
}
```

<h3 id="community_tag_workshop_my_participation_patch-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[WorkshopParticipant](#schemaworkshopparticipant)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Participation not found.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GET /api/profiles/tags/popular/

<a id="opIdcommunity_tags_popular"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/profiles/tags/popular/ \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /api/profiles/tags/popular/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/api/profiles/tags/popular/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/api/profiles/tags/popular/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/api/profiles/tags/popular/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/profiles/tags/popular/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/profiles/tags/popular/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/profiles/tags/popular/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```


List the top community tags by member count. Supports `limit` (default 10, capped at 50) and `window` (`all`, `7d`, `30d`; defaults to `all`). Ties break on most recent creation.

> Example responses

> 200 Response

```json
[
  {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "slug": "string",
    "description": "string",
    "location": {
      "latitude": 0.1,
      "longitude": 0.1
    },
    "member_count": 0,
    "created_at": "2019-08-24T14:15:22Z"
  }
]
```

<h3 id="community_tags_popular-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid limit or window value.|None|

<h3 id="community_tags_popular-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[CommunityTagList](#schemacommunitytaglist)]|false|none|[Read serializer for community tag list items.]|
|» id|string(uuid)|true|read-only|none|
|» name|string|true|read-only|none|
|» slug|string|true|read-only|none|
|» description|string|true|read-only|none|
|» location|object¦null|true|read-only|none|
|»» latitude|number(float)|false|none|none|
|»» longitude|number(float)|false|none|none|
|» member_count|integer|true|read-only|none|
|» created_at|string(date-time)|true|read-only|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth, None
</aside>

# Schemas

<h2 id="tocS_ActionEnum">ActionEnum</h2>
<!-- backwards compatibility -->
<a id="schemaactionenum"></a>
<a id="schema_ActionEnum"></a>
<a id="tocSactionenum"></a>
<a id="tocsactionenum"></a>

```json
"accept"

```

* `accept` - accept
* `reject` - reject

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `accept` - accept<br>* `reject` - reject|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|accept|
|*anonymous*|reject|

<h2 id="tocS_AdminUserUpdate">AdminUserUpdate</h2>
<!-- backwards compatibility -->
<a id="schemaadminuserupdate"></a>
<a id="schema_AdminUserUpdate"></a>
<a id="tocSadminuserupdate"></a>
<a id="tocsadminuserupdate"></a>

```json
{
  "is_banned": true
}

```

Serializer for admin user update (ban/unban).

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|is_banned|boolean|true|none|none|

<h2 id="tocS_AppUsageModeEnum">AppUsageModeEnum</h2>
<!-- backwards compatibility -->
<a id="schemaappusagemodeenum"></a>
<a id="schema_AppUsageModeEnum"></a>
<a id="tocSappusagemodeenum"></a>
<a id="tocsappusagemodeenum"></a>

```json
"MENTEE"

```

* `MENTEE` - Mentee
* `MENTOR` - Mentor
* `ADMIN` - Admin

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `MENTEE` - Mentee<br>* `MENTOR` - Mentor<br>* `ADMIN` - Admin|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|MENTEE|
|*anonymous*|MENTOR|
|*anonymous*|ADMIN|

<h2 id="tocS_AuthProviderEnum">AuthProviderEnum</h2>
<!-- backwards compatibility -->
<a id="schemaauthproviderenum"></a>
<a id="schema_AuthProviderEnum"></a>
<a id="tocSauthproviderenum"></a>
<a id="tocsauthproviderenum"></a>

```json
"LOCAL"

```

* `LOCAL` - Local
* `GOOGLE` - Google

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `LOCAL` - Local<br>* `GOOGLE` - Google|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|LOCAL|
|*anonymous*|GOOGLE|

<h2 id="tocS_AuthResponse">AuthResponse</h2>
<!-- backwards compatibility -->
<a id="schemaauthresponse"></a>
<a id="schema_AuthResponse"></a>
<a id="tocSauthresponse"></a>
<a id="tocsauthresponse"></a>

```json
{
  "access_token": "string",
  "refresh_token": "string",
  "user": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "email": "user@example.com",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "role": "GUEST",
    "auth_provider": "LOCAL",
    "app_usage_mode": "MENTEE",
    "is_active": true,
    "is_email_verified": true,
    "created_at": "2019-08-24T14:15:22Z"
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|access_token|string|true|read-only|none|
|refresh_token|string|true|read-only|none|
|user|[UserResponse](#schemauserresponse)|true|read-only|none|

<h2 id="tocS_AvailabilitySlot">AvailabilitySlot</h2>
<!-- backwards compatibility -->
<a id="schemaavailabilityslot"></a>
<a id="schema_AvailabilitySlot"></a>
<a id="tocSavailabilityslot"></a>
<a id="tocsavailabilityslot"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z",
  "status": "AVAILABLE",
  "bookedBy": "string",
  "bookedAt": "2019-08-24T14:15:22Z",
  "sessionId": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}

```

Read serializer for mentor availability slots.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|date|string(date)|true|read-only|Return slot date in project timezone.|
|startTime|string(time)|true|read-only|Return slot start time in project timezone.|
|endTime|string(time)|true|read-only|Return slot end time in project timezone.|
|status|[AvailabilitySlotStatusEnum](#schemaavailabilityslotstatusenum)|true|read-only|* `AVAILABLE` - Available<br>* `PENDING` - Pending<br>* `BOOKED` - Booked|
|bookedBy|string|true|read-only|Return booking owner's profile username when available.|
|bookedAt|string(date-time)|true|read-only|none|
|sessionId|string|true|read-only|Return the ID of an active MeetingSession associated with this slot.|
|created_at|string(date-time)|true|read-only|none|
|updated_at|string(date-time)|true|read-only|none|

<h2 id="tocS_AvailabilitySlotStatusEnum">AvailabilitySlotStatusEnum</h2>
<!-- backwards compatibility -->
<a id="schemaavailabilityslotstatusenum"></a>
<a id="schema_AvailabilitySlotStatusEnum"></a>
<a id="tocSavailabilityslotstatusenum"></a>
<a id="tocsavailabilityslotstatusenum"></a>

```json
"AVAILABLE"

```

* `AVAILABLE` - Available
* `PENDING` - Pending
* `BOOKED` - Booked

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `AVAILABLE` - Available<br>* `PENDING` - Pending<br>* `BOOKED` - Booked|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|AVAILABLE|
|*anonymous*|PENDING|
|*anonymous*|BOOKED|

<h2 id="tocS_AvailabilitySlotWrite">AvailabilitySlotWrite</h2>
<!-- backwards compatibility -->
<a id="schemaavailabilityslotwrite"></a>
<a id="schema_AvailabilitySlotWrite"></a>
<a id="tocSavailabilityslotwrite"></a>
<a id="tocsavailabilityslotwrite"></a>

```json
{
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z"
}

```

Create/update serializer for mentor availability slots.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|date|string(date)|false|none|none|
|startTime|string(time)|false|none|none|
|endTime|string(time)|false|none|none|

<h2 id="tocS_BannedAwareTokenRefresh">BannedAwareTokenRefresh</h2>
<!-- backwards compatibility -->
<a id="schemabannedawaretokenrefresh"></a>
<a id="schema_BannedAwareTokenRefresh"></a>
<a id="tocSbannedawaretokenrefresh"></a>
<a id="tocsbannedawaretokenrefresh"></a>

```json
{
  "refresh": "string",
  "access": "string"
}

```

Refresh serializer that blocks token refresh for banned users.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|refresh|string|true|none|none|
|access|string|true|read-only|none|

<h2 id="tocS_BlankEnum">BlankEnum</h2>
<!-- backwards compatibility -->
<a id="schemablankenum"></a>
<a id="schema_BlankEnum"></a>
<a id="tocSblankenum"></a>
<a id="tocsblankenum"></a>

```json
""

```

### Properties

*None*

<h2 id="tocS_CanceledByRoleEnum">CanceledByRoleEnum</h2>
<!-- backwards compatibility -->
<a id="schemacanceledbyroleenum"></a>
<a id="schema_CanceledByRoleEnum"></a>
<a id="tocScanceledbyroleenum"></a>
<a id="tocscanceledbyroleenum"></a>

```json
"MENTOR"

```

* `MENTOR` - Mentor
* `MENTEE` - Mentee

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `MENTOR` - Mentor<br>* `MENTEE` - Mentee|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|MENTOR|
|*anonymous*|MENTEE|

<h2 id="tocS_CoPCreate">CoPCreate</h2>
<!-- backwards compatibility -->
<a id="schemacopcreate"></a>
<a id="schema_CoPCreate"></a>
<a id="tocScopcreate"></a>
<a id="tocscopcreate"></a>

```json
{
  "event_type": "achievement",
  "content": "string",
  "media_url": "string",
  "show_on_profile": false,
  "timestamp": "2019-08-24T14:15:22Z",
  "tagged_users": [
    "string"
  ]
}

```

Write serializer for creating a community post (CoP).

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|event_type|[EventTypeEnum](#schemaeventtypeenum)|true|none|* `achievement` - achievement<br>* `social` - social<br>* `progress` - progress|
|content|string|true|none|none|
|media_url|string¦null|false|none|none|
|show_on_profile|boolean|false|none|none|
|timestamp|string(date-time)¦null|false|none|none|
|tagged_users|[string]|false|none|none|

<h2 id="tocS_CommunityPost">CommunityPost</h2>
<!-- backwards compatibility -->
<a id="schemacommunitypost"></a>
<a id="schema_CommunityPost"></a>
<a id="tocScommunitypost"></a>
<a id="tocscommunitypost"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "source_id": "string",
  "category": "string",
  "event_type": "string",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "last_edited": "2019-08-24T14:15:22Z",
  "show_on_profile": true,
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_slug": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "http://example.com",
    "title": "string",
    "show_initials_only": true
  },
  "tagged_users": [
    {
      "property1": "string",
      "property2": "string"
    }
  ]
}

```

Read serializer for community feed items (CoP).

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|source_id|string|true|read-only|none|
|category|string|true|read-only|none|
|event_type|string|true|read-only|none|
|content|string|true|read-only|none|
|media_url|string¦null|true|read-only|none|
|timestamp|string(date-time)|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|
|last_edited|string(date-time)¦null|true|read-only|none|
|show_on_profile|boolean|true|read-only|none|
|community_id|string(uuid)|true|read-only|none|
|community_slug|string¦null|true|read-only|none|
|author|[ProfilePostAuthor](#schemaprofilepostauthor)|true|read-only|Compact profile representation for profile post responses.|
|tagged_users|[object]|true|read-only|Extract and return tagged users from payload.<br><br>Returns only user_id and username fields for each tagged user.|
|» **additionalProperties**|string|false|none|none|

<h2 id="tocS_CommunityPostFeed">CommunityPostFeed</h2>
<!-- backwards compatibility -->
<a id="schemacommunitypostfeed"></a>
<a id="schema_CommunityPostFeed"></a>
<a id="tocScommunitypostfeed"></a>
<a id="tocscommunitypostfeed"></a>

```json
{
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "source_id": "string",
      "category": "string",
      "event_type": "string",
      "content": "string",
      "media_url": "string",
      "timestamp": "2019-08-24T14:15:22Z",
      "created_at": "2019-08-24T14:15:22Z",
      "last_edited": "2019-08-24T14:15:22Z",
      "show_on_profile": true,
      "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
      "community_slug": "string",
      "author": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "http://example.com",
        "title": "string",
        "show_initials_only": true
      },
      "tagged_users": [
        {
          "property1": "string",
          "property2": "string"
        }
      ]
    }
  ]
}

```

Paginated response wrapper for community posts feed.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|true|read-only|none|
|offset|integer|true|read-only|none|
|limit|integer|true|read-only|none|
|results|[[CommunityPost](#schemacommunitypost)]|true|read-only|[Read serializer for community feed items (CoP).]|

<h2 id="tocS_CommunityTagCreate">CommunityTagCreate</h2>
<!-- backwards compatibility -->
<a id="schemacommunitytagcreate"></a>
<a id="schema_CommunityTagCreate"></a>
<a id="tocScommunitytagcreate"></a>
<a id="tocscommunitytagcreate"></a>

```json
{
  "name": "string",
  "description": ""
}

```

Write serializer for creating a new community tag.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|true|none|none|
|description|string|false|none|none|

<h2 id="tocS_CommunityTagDetail">CommunityTagDetail</h2>
<!-- backwards compatibility -->
<a id="schemacommunitytagdetail"></a>
<a id="schema_CommunityTagDetail"></a>
<a id="tocScommunitytagdetail"></a>
<a id="tocscommunitytagdetail"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "name": "string",
  "slug": "string",
  "description": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "member_count": 0,
  "created_by_username": "string",
  "is_member": true,
  "created_at": "2019-08-24T14:15:22Z"
}

```

Read serializer for community tag detail, includes creator info.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|name|string|true|read-only|none|
|slug|string|true|read-only|none|
|description|string|true|read-only|none|
|location|object¦null|true|read-only|none|
|» latitude|number(float)|false|none|none|
|» longitude|number(float)|false|none|none|
|member_count|integer|true|read-only|none|
|created_by_username|string|true|read-only|none|
|is_member|boolean|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|

<h2 id="tocS_CommunityTagList">CommunityTagList</h2>
<!-- backwards compatibility -->
<a id="schemacommunitytaglist"></a>
<a id="schema_CommunityTagList"></a>
<a id="tocScommunitytaglist"></a>
<a id="tocscommunitytaglist"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "name": "string",
  "slug": "string",
  "description": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "member_count": 0,
  "created_at": "2019-08-24T14:15:22Z"
}

```

Read serializer for community tag list items.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|name|string|true|read-only|none|
|slug|string|true|read-only|none|
|description|string|true|read-only|none|
|location|object¦null|true|read-only|none|
|» latitude|number(float)|false|none|none|
|» longitude|number(float)|false|none|none|
|member_count|integer|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|

<h2 id="tocS_CommunityTagListResponse">CommunityTagListResponse</h2>
<!-- backwards compatibility -->
<a id="schemacommunitytaglistresponse"></a>
<a id="schema_CommunityTagListResponse"></a>
<a id="tocScommunitytaglistresponse"></a>
<a id="tocscommunitytaglistresponse"></a>

```json
{
  "count": 0,
  "page": 0,
  "pageSize": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "name": "string",
      "slug": "string",
      "description": "string",
      "location": {
        "latitude": 0.1,
        "longitude": 0.1
      },
      "member_count": 0,
      "created_at": "2019-08-24T14:15:22Z"
    }
  ]
}

```

Paginated response wrapper for community tag listing.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|true|none|none|
|page|integer|true|none|none|
|pageSize|integer|true|none|none|
|results|[[CommunityTagList](#schemacommunitytaglist)]|true|none|[Read serializer for community tag list items.]|

<h2 id="tocS_CommunityTagMembership">CommunityTagMembership</h2>
<!-- backwards compatibility -->
<a id="schemacommunitytagmembership"></a>
<a id="schema_CommunityTagMembership"></a>
<a id="tocScommunitytagmembership"></a>
<a id="tocscommunitytagmembership"></a>

```json
{
  "tag_id": "39c8a0b3-fbe8-4801-95bf-e8a0792edf1d",
  "tag_name": "string",
  "tag_slug": "string",
  "joined": true
}

```

Response serializer for join/leave operations.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|tag_id|string(uuid)|true|none|none|
|tag_name|string|true|none|none|
|tag_slug|string|true|none|none|
|joined|boolean|true|none|none|

<h2 id="tocS_Conversation">Conversation</h2>
<!-- backwards compatibility -->
<a id="schemaconversation"></a>
<a id="schema_Conversation"></a>
<a id="tocSconversation"></a>
<a id="tocsconversation"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "match_id": "89006248-1085-4089-ad02-d2cbc517e718",
  "mentor": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "mentee": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "unread_count": 0,
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}

```

Serializer for private conversations tied to a mentorship match.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|match_id|string(uuid)|true|read-only|none|
|mentor|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|mentee|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|unread_count|integer|true|read-only|Return the number of unread messages for the current user in this conversation.|
|created_at|string(date-time)|true|read-only|none|
|updated_at|string(date-time)|true|read-only|none|

<h2 id="tocS_DeviceTypeEnum">DeviceTypeEnum</h2>
<!-- backwards compatibility -->
<a id="schemadevicetypeenum"></a>
<a id="schema_DeviceTypeEnum"></a>
<a id="tocSdevicetypeenum"></a>
<a id="tocsdevicetypeenum"></a>

```json
"web"

```

* `web` - Web
* `android` - Android
* `ios` - iOS

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `web` - Web<br>* `android` - Android<br>* `ios` - iOS|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|web|
|*anonymous*|android|
|*anonymous*|ios|

<h2 id="tocS_EventTypeEnum">EventTypeEnum</h2>
<!-- backwards compatibility -->
<a id="schemaeventtypeenum"></a>
<a id="schema_EventTypeEnum"></a>
<a id="tocSeventtypeenum"></a>
<a id="tocseventtypeenum"></a>

```json
"achievement"

```

* `achievement` - achievement
* `social` - social
* `progress` - progress

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `achievement` - achievement<br>* `social` - social<br>* `progress` - progress|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|achievement|
|*anonymous*|social|
|*anonymous*|progress|

<h2 id="tocS_FCMToken">FCMToken</h2>
<!-- backwards compatibility -->
<a id="schemafcmtoken"></a>
<a id="schema_FCMToken"></a>
<a id="tocSfcmtoken"></a>
<a id="tocsfcmtoken"></a>

```json
{
  "token": "string",
  "device_type": "web"
}

```

Serializer for FCMToken model.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|token|string|true|none|none|
|device_type|[DeviceTypeEnum](#schemadevicetypeenum)|false|none|* `web` - Web<br>* `android` - Android<br>* `ios` - iOS|

<h2 id="tocS_Feedback">Feedback</h2>
<!-- backwards compatibility -->
<a id="schemafeedback"></a>
<a id="schema_Feedback"></a>
<a id="tocSfeedback"></a>
<a id="tocsfeedback"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "match": "9e05e465-5e63-4864-ac05-25377f6afb76",
  "submitted_by": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "rating": 0,
  "text": "string",
  "created_at": "2019-08-24T14:15:22Z"
}

```

Read serializer for feedback entries.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|match|string(uuid)|true|read-only|none|
|submitted_by|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|rating|integer|true|read-only|none|
|text|string|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|

<h2 id="tocS_FeedbackCreate">FeedbackCreate</h2>
<!-- backwards compatibility -->
<a id="schemafeedbackcreate"></a>
<a id="schema_FeedbackCreate"></a>
<a id="tocSfeedbackcreate"></a>
<a id="tocsfeedbackcreate"></a>

```json
{
  "rating": 1,
  "text": ""
}

```

Write serializer for submitting feedback on a match.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|rating|integer|true|none|none|
|text|string|false|none|none|

<h2 id="tocS_ForgotPassword">ForgotPassword</h2>
<!-- backwards compatibility -->
<a id="schemaforgotpassword"></a>
<a id="schema_ForgotPassword"></a>
<a id="tocSforgotpassword"></a>
<a id="tocsforgotpassword"></a>

```json
{
  "email": "user@example.com"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string(email)|true|none|none|

<h2 id="tocS_JourneyEvent">JourneyEvent</h2>
<!-- backwards compatibility -->
<a id="schemajourneyevent"></a>
<a id="schema_JourneyEvent"></a>
<a id="tocSjourneyevent"></a>
<a id="tocsjourneyevent"></a>

```json
{
  "id": "string",
  "type": "string",
  "category": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "last_edited": "2019-08-24T14:15:22Z",
  "actor_role": "string",
  "payload": null,
  "content": "",
  "media_url": "string",
  "show_on_profile": false,
  "author": {
    "property1": null,
    "property2": null
  },
  "is_editable": true
}

```

Read serializer for a single match journey event item.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|read-only|none|
|type|string|true|read-only|none|
|category|string|true|read-only|none|
|timestamp|string(date-time)|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|
|last_edited|string(date-time)¦null|true|read-only|none|
|actor_role|string|true|read-only|none|
|payload|any|true|read-only|none|
|content|string|true|read-only|none|
|media_url|string¦null|true|read-only|none|
|show_on_profile|boolean|true|read-only|none|
|author|object¦null|true|read-only|Return compact profile summary for the event author, or None for AGTE events.|
|» **additionalProperties**|any|false|none|none|
|is_editable|boolean|true|read-only|Return True only for MCTE events (soft-deleted ones are excluded from feed).|

<h2 id="tocS_JourneyFeed">JourneyFeed</h2>
<!-- backwards compatibility -->
<a id="schemajourneyfeed"></a>
<a id="schema_JourneyFeed"></a>
<a id="tocSjourneyfeed"></a>
<a id="tocsjourneyfeed"></a>

```json
{
  "ordering": "desc",
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "string",
      "type": "string",
      "category": "string",
      "timestamp": "2019-08-24T14:15:22Z",
      "created_at": "2019-08-24T14:15:22Z",
      "last_edited": "2019-08-24T14:15:22Z",
      "actor_role": "string",
      "payload": null,
      "content": "",
      "media_url": "string",
      "show_on_profile": false,
      "author": {
        "property1": null,
        "property2": null
      },
      "is_editable": true
    }
  ]
}

```

Read serializer for the paginated match journey feed envelope.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|ordering|[OrderingEnum](#schemaorderingenum)|true|read-only|* `desc` - desc|
|count|integer|true|read-only|none|
|offset|integer|true|read-only|none|
|limit|integer|true|read-only|none|
|results|[[JourneyEvent](#schemajourneyevent)]|true|read-only|[Read serializer for a single match journey event item.]|

<h2 id="tocS_Login">Login</h2>
<!-- backwards compatibility -->
<a id="schemalogin"></a>
<a id="schema_Login"></a>
<a id="tocSlogin"></a>
<a id="tocslogin"></a>

```json
{
  "email": "user@example.com",
  "password": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string(email)|true|none|none|
|password|string|true|write-only|none|

<h2 id="tocS_Logout">Logout</h2>
<!-- backwards compatibility -->
<a id="schemalogout"></a>
<a id="schema_Logout"></a>
<a id="tocSlogout"></a>
<a id="tocslogout"></a>

```json
{
  "refresh_token": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|refresh_token|string|true|none|none|

<h2 id="tocS_MCTECreate">MCTECreate</h2>
<!-- backwards compatibility -->
<a id="schemamctecreate"></a>
<a id="schema_MCTECreate"></a>
<a id="tocSmctecreate"></a>
<a id="tocsmctecreate"></a>

```json
{
  "event_type": "achievement",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "show_on_profile": false
}

```

Write serializer for creating a manually-created timeline event.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|event_type|[EventTypeEnum](#schemaeventtypeenum)|true|none|* `achievement` - achievement<br>* `social` - social<br>* `progress` - progress|
|content|string|true|none|none|
|media_url|string¦null|false|none|none|
|timestamp|string(date-time)¦null|false|none|none|
|show_on_profile|boolean|false|none|none|

<h2 id="tocS_MCTEEvent">MCTEEvent</h2>
<!-- backwards compatibility -->
<a id="schemamcteevent"></a>
<a id="schema_MCTEEvent"></a>
<a id="tocSmcteevent"></a>
<a id="tocsmcteevent"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "source_id": "string",
  "event_type": "string",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "last_edited": "2019-08-24T14:15:22Z",
  "show_on_profile": true,
  "actor_role": "string",
  "author": {
    "property1": null,
    "property2": null
  }
}

```

Read serializer for a single MCTE event item.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|source_id|string|true|read-only|none|
|event_type|string|true|read-only|none|
|content|string|true|read-only|none|
|media_url|string¦null|true|read-only|none|
|timestamp|string(date-time)|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|
|last_edited|string(date-time)¦null|true|read-only|none|
|show_on_profile|boolean|true|read-only|none|
|actor_role|string|true|read-only|none|
|author|object¦null|true|read-only|Return compact profile summary for the event author.|
|» **additionalProperties**|any|false|none|none|

<h2 id="tocS_MCTEFeed">MCTEFeed</h2>
<!-- backwards compatibility -->
<a id="schemamctefeed"></a>
<a id="schema_MCTEFeed"></a>
<a id="tocSmctefeed"></a>
<a id="tocsmctefeed"></a>

```json
{
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "source_id": "string",
      "event_type": "string",
      "content": "string",
      "media_url": "string",
      "timestamp": "2019-08-24T14:15:22Z",
      "created_at": "2019-08-24T14:15:22Z",
      "last_edited": "2019-08-24T14:15:22Z",
      "show_on_profile": true,
      "actor_role": "string",
      "author": {
        "property1": null,
        "property2": null
      }
    }
  ]
}

```

Read serializer for the paginated MCTE event list envelope.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|true|read-only|none|
|offset|integer|true|read-only|none|
|limit|integer|true|read-only|none|
|results|[[MCTEEvent](#schemamcteevent)]|true|read-only|[Read serializer for a single MCTE event item.]|

<h2 id="tocS_Match">Match</h2>
<!-- backwards compatibility -->
<a id="schemamatch"></a>
<a id="schema_Match"></a>
<a id="tocSmatch"></a>
<a id="tocsmatch"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "mentor": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "mentee": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "request_id": "266ea41d-adf5-480b-af50-15b940c2b846",
  "is_active": true
}

```

Read serializer for mentorship matches.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|mentor|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|mentee|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|request_id|string(uuid)|true|read-only|none|
|is_active|boolean|true|read-only|none|

<h2 id="tocS_MeetingSession">MeetingSession</h2>
<!-- backwards compatibility -->
<a id="schemameetingsession"></a>
<a id="schema_MeetingSession"></a>
<a id="tocSmeetingsession"></a>
<a id="tocsmeetingsession"></a>

```json
{
  "session_id": "1ffd059c-17ea-40a8-8aef-70fd0307db82",
  "match_id": "89006248-1085-4089-ad02-d2cbc517e718",
  "mentor": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "mentee": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "source_slot_id": "f1564187-ea88-4e41-88b7-7fc429683d26",
  "scheduled_start_at": "string",
  "scheduled_end_at": "string",
  "status": "SCHEDULED",
  "display_status": "string",
  "my_role": "string",
  "allowed_actions": [
    "string"
  ],
  "canceled_by_role": "MENTOR",
  "cancel_reason": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}

```

Read serializer for canonical mentorship meeting sessions.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|session_id|string(uuid)|true|read-only|none|
|match_id|string(uuid)|true|read-only|none|
|mentor|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|mentee|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|source_slot_id|string(uuid)¦null|true|read-only|none|
|scheduled_start_at|string|true|read-only|Return session start time in project local timezone.|
|scheduled_end_at|string|true|read-only|Return session end time in project local timezone.|
|status|[MeetingSessionStatusEnum](#schemameetingsessionstatusenum)|true|read-only|* `SCHEDULED` - Scheduled<br>* `RESCHEDULED` - Rescheduled<br>* `CANCELED` - Canceled<br>* `COMPLETED` - Completed|
|display_status|string|true|read-only|Return computed status including implicit completion for past sessions.|
|my_role|string|true|read-only|Return the authenticated caller role for this session.|
|allowed_actions|[string]|true|read-only|Return allowed actions for the authenticated caller.|
|canceled_by_role|[CanceledByRoleEnum](#schemacanceledbyroleenum)|true|read-only|* `MENTOR` - Mentor<br>* `MENTEE` - Mentee|
|cancel_reason|string|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|
|updated_at|string(date-time)|true|read-only|none|

<h2 id="tocS_MeetingSessionStatusEnum">MeetingSessionStatusEnum</h2>
<!-- backwards compatibility -->
<a id="schemameetingsessionstatusenum"></a>
<a id="schema_MeetingSessionStatusEnum"></a>
<a id="tocSmeetingsessionstatusenum"></a>
<a id="tocsmeetingsessionstatusenum"></a>

```json
"SCHEDULED"

```

* `SCHEDULED` - Scheduled
* `RESCHEDULED` - Rescheduled
* `CANCELED` - Canceled
* `COMPLETED` - Completed

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `SCHEDULED` - Scheduled<br>* `RESCHEDULED` - Rescheduled<br>* `CANCELED` - Canceled<br>* `COMPLETED` - Completed|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|SCHEDULED|
|*anonymous*|RESCHEDULED|
|*anonymous*|CANCELED|
|*anonymous*|COMPLETED|

<h2 id="tocS_MentorProfileResponse">MentorProfileResponse</h2>
<!-- backwards compatibility -->
<a id="schemamentorprofileresponse"></a>
<a id="schema_MentorProfileResponse"></a>
<a id="tocSmentorprofileresponse"></a>
<a id="tocsmentorprofileresponse"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "string",
  "full_name": "string",
  "title": "string",
  "bio": "string",
  "show_initials_only": true,
  "share_precise_location": true,
  "picture_url": "http://example.com",
  "skills": [
    "string"
  ],
  "average_rating": "string",
  "review_count": 0,
  "total_mentee_count": 0,
  "linkedin_url": "http://example.com",
  "audio_url": "http://example.com",
  "video_url": "http://example.com",
  "is_overloaded": true,
  "active_matches_count": 0,
  "overload_threshold": 0
}

```

Read serializer for mentor profile data.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|username|string|true|read-only|none|
|full_name|string|true|read-only|Return display name or initials based on 'show_initials_only' setting.|
|title|string|true|read-only|none|
|bio|string|true|read-only|none|
|show_initials_only|boolean|true|read-only|none|
|share_precise_location|boolean|true|read-only|none|
|picture_url|string(uri)|true|read-only|Return uploaded picture URL or external URL fallback, respecting privacy.|
|skills|[string]|true|read-only|none|
|average_rating|string(decimal)|true|read-only|none|
|review_count|integer|true|read-only|none|
|total_mentee_count|integer|true|read-only|none|
|linkedin_url|string(uri)|true|read-only|none|
|audio_url|string(uri)|true|read-only|Return audio URL, respecting privacy.|
|video_url|string(uri)|true|read-only|Return video URL, respecting privacy.|
|is_overloaded|boolean|true|read-only|Return True when active matches meet or exceed the threshold.|
|active_matches_count|integer|true|read-only|Return number of currently active mentorship matches for this mentor.|
|overload_threshold|integer|true|read-only|Return current overload threshold from settings.|

<h2 id="tocS_MentorshipRequest">MentorshipRequest</h2>
<!-- backwards compatibility -->
<a id="schemamentorshiprequest"></a>
<a id="schema_MentorshipRequest"></a>
<a id="tocSmentorshiprequest"></a>
<a id="tocsmentorshiprequest"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "mentor": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "mentee": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "slot_id": "d523579d-6c79-4c6c-b245-75caa273f86e",
  "slot_date": "string",
  "slot_start_time": "string",
  "slot_end_time": "string",
  "status": "PENDING",
  "cover_letter": "string",
  "is_mentor_overloaded": true,
  "created_at": "2019-08-24T14:15:22Z",
  "responded_at": "2019-08-24T14:15:22Z"
}

```

Read serializer for mentorship requests.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|mentor|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|mentee|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|slot_id|string(uuid)|true|read-only|none|
|slot_date|string¦null|true|read-only|Return selected slot date in project local timezone.|
|slot_start_time|string¦null|true|read-only|Return selected slot start time in project local timezone.|
|slot_end_time|string¦null|true|read-only|Return selected slot end time in project local timezone.|
|status|[MentorshipRequestStatusEnum](#schemamentorshiprequeststatusenum)|true|read-only|* `PENDING` - Pending<br>* `ACCEPTED` - Accepted<br>* `REJECTED` - Rejected|
|cover_letter|string|true|read-only|none|
|is_mentor_overloaded|boolean|true|read-only|Return True when the mentor has reached the active session limit.|
|created_at|string(date-time)|true|read-only|none|
|responded_at|string(date-time)¦null|true|read-only|none|

<h2 id="tocS_MentorshipRequestCreate">MentorshipRequestCreate</h2>
<!-- backwards compatibility -->
<a id="schemamentorshiprequestcreate"></a>
<a id="schema_MentorshipRequestCreate"></a>
<a id="tocSmentorshiprequestcreate"></a>
<a id="tocsmentorshiprequestcreate"></a>

```json
{
  "mentor_username": "string",
  "slot_id": "d523579d-6c79-4c6c-b245-75caa273f86e",
  "cover_letter": ""
}

```

Write serializer for creating a new mentorship request.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|mentor_username|string|true|none|none|
|slot_id|string(uuid)|true|none|none|
|cover_letter|string|false|none|none|

<h2 id="tocS_MentorshipRequestStatusEnum">MentorshipRequestStatusEnum</h2>
<!-- backwards compatibility -->
<a id="schemamentorshiprequeststatusenum"></a>
<a id="schema_MentorshipRequestStatusEnum"></a>
<a id="tocSmentorshiprequeststatusenum"></a>
<a id="tocsmentorshiprequeststatusenum"></a>

```json
"PENDING"

```

* `PENDING` - Pending
* `ACCEPTED` - Accepted
* `REJECTED` - Rejected

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `PENDING` - Pending<br>* `ACCEPTED` - Accepted<br>* `REJECTED` - Rejected|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|PENDING|
|*anonymous*|ACCEPTED|
|*anonymous*|REJECTED|

<h2 id="tocS_Message">Message</h2>
<!-- backwards compatibility -->
<a id="schemamessage"></a>
<a id="schema_Message"></a>
<a id="tocSmessage"></a>
<a id="tocsmessage"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "conversation_id": "cc71b11a-25cd-4c2d-9950-df2cc38e3407",
  "sender": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "body": "string",
  "attachment_url": "string",
  "original_filename": "string",
  "read_receipts": {
    "property1": null,
    "property2": null
  },
  "status_for_me": "string",
  "created_at": "2019-08-24T14:15:22Z"
}

```

Serializer for messages inside a private conversation.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|conversation_id|string(uuid)|true|read-only|none|
|sender|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|body|string|false|none|none|
|attachment_url|string¦null|true|read-only|Return the public URL for an attached file, if present.|
|original_filename|string¦null|true|read-only|none|
|read_receipts|object|true|read-only|Return read receipt statuses for all users.|
|» **additionalProperties**|any|false|none|none|
|status_for_me|string|true|read-only|Return the status of this message for the current user.|
|created_at|string(date-time)|true|read-only|none|

<h2 id="tocS_Notification">Notification</h2>
<!-- backwards compatibility -->
<a id="schemanotification"></a>
<a id="schema_Notification"></a>
<a id="tocSnotification"></a>
<a id="tocsnotification"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "type": "new_mentorship_request",
  "title": "string",
  "message": "string",
  "actor": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "resource_type": "string",
  "resource_id": "4d5215ed-38bb-48ed-879a-fdb9ca58522f",
  "action_url": "http://example.com",
  "extra_metadata": null,
  "is_read": true,
  "created_at": "2019-08-24T14:15:22Z"
}

```

Serializer for Notification model.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|type|[TypeEnum](#schematypeenum)|true|none|* `new_mentorship_request` - New Mentorship Request<br>* `mentorship_request_rejected` - Mentorship Request Rejected<br>* `new_match` - New Match<br>* `slot_booked` - Slot Booked<br>* `session_canceled` - Session Canceled<br>* `session_rescheduled` - Session Rescheduled<br>* `match_deactivated` - Match Deactivated<br>* `new_message` - New Message<br>* `new_feedback_available` - New Feedback Available<br>* `tag_new_member` - Tag New Member<br>* `tag_description_updated` - Tag Description Updated<br>* `tag_deleted` - Tag Deleted<br>* `tag_matches_interest` - Tag Matches Interest<br>* `report_resolved` - Report Resolved<br>* `workshop_cancelled` - Workshop Cancelled<br>* `workshop_rescheduled` - Workshop Rescheduled|
|title|string|false|none|none|
|message|string|true|none|none|
|actor|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|resource_type|string|false|none|none|
|resource_id|string(uuid)¦null|false|none|none|
|action_url|string(uri)|false|none|none|
|extra_metadata|any|false|none|none|
|is_read|boolean|false|none|none|
|created_at|string(date-time)|true|read-only|none|

<h2 id="tocS_NullEnum">NullEnum</h2>
<!-- backwards compatibility -->
<a id="schemanullenum"></a>
<a id="schema_NullEnum"></a>
<a id="tocSnullenum"></a>
<a id="tocsnullenum"></a>

```json
null

```

### Properties

*None*

<h2 id="tocS_OAuthLogin">OAuthLogin</h2>
<!-- backwards compatibility -->
<a id="schemaoauthlogin"></a>
<a id="schema_OAuthLogin"></a>
<a id="tocSoauthlogin"></a>
<a id="tocsoauthlogin"></a>

```json
{
  "id_token": "string"
}

```

Write serializer for OAuth token exchange.

Provider selection is determined by the URL route, so the serializer
only validates the presence of the ``id_token`` field.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id_token|string|true|none|none|

<h2 id="tocS_OrderingEnum">OrderingEnum</h2>
<!-- backwards compatibility -->
<a id="schemaorderingenum"></a>
<a id="schema_OrderingEnum"></a>
<a id="tocSorderingenum"></a>
<a id="tocsorderingenum"></a>

```json
"desc"

```

* `desc` - desc

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `desc` - desc|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|desc|

<h2 id="tocS_PatchedAdminUserUpdate">PatchedAdminUserUpdate</h2>
<!-- backwards compatibility -->
<a id="schemapatchedadminuserupdate"></a>
<a id="schema_PatchedAdminUserUpdate"></a>
<a id="tocSpatchedadminuserupdate"></a>
<a id="tocspatchedadminuserupdate"></a>

```json
{
  "is_banned": true
}

```

Serializer for admin user update (ban/unban).

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|is_banned|boolean|false|none|none|

<h2 id="tocS_PatchedAvailabilitySlotWrite">PatchedAvailabilitySlotWrite</h2>
<!-- backwards compatibility -->
<a id="schemapatchedavailabilityslotwrite"></a>
<a id="schema_PatchedAvailabilitySlotWrite"></a>
<a id="tocSpatchedavailabilityslotwrite"></a>
<a id="tocspatchedavailabilityslotwrite"></a>

```json
{
  "date": "2019-08-24",
  "startTime": "14:15:22Z",
  "endTime": "14:15:22Z"
}

```

Create/update serializer for mentor availability slots.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|date|string(date)|false|none|none|
|startTime|string(time)|false|none|none|
|endTime|string(time)|false|none|none|

<h2 id="tocS_PatchedCoPUpdate">PatchedCoPUpdate</h2>
<!-- backwards compatibility -->
<a id="schemapatchedcopupdate"></a>
<a id="schema_PatchedCoPUpdate"></a>
<a id="tocSpatchedcopupdate"></a>
<a id="tocspatchedcopupdate"></a>

```json
{
  "content": "string",
  "event_type": "achievement",
  "media_url": "string",
  "show_on_profile": true,
  "tagged_users": [
    "string"
  ]
}

```

Write serializer for partially updating a community post.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|content|string|false|none|none|
|event_type|[EventTypeEnum](#schemaeventtypeenum)|false|none|* `achievement` - achievement<br>* `social` - social<br>* `progress` - progress|
|media_url|string¦null|false|none|none|
|show_on_profile|boolean|false|none|none|
|tagged_users|[string]|false|none|none|

<h2 id="tocS_PatchedCommunityTagUpdate">PatchedCommunityTagUpdate</h2>
<!-- backwards compatibility -->
<a id="schemapatchedcommunitytagupdate"></a>
<a id="schema_PatchedCommunityTagUpdate"></a>
<a id="tocSpatchedcommunitytagupdate"></a>
<a id="tocspatchedcommunitytagupdate"></a>

```json
{
  "description": "string"
}

```

Write serializer for updating an existing community tag.

Only `description` is writable. Any other fields in the payload
(e.g. `name`, `slug`) are silently ignored to keep tag URLs stable.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|description|string|false|none|none|

<h2 id="tocS_PatchedMCTEUpdate">PatchedMCTEUpdate</h2>
<!-- backwards compatibility -->
<a id="schemapatchedmcteupdate"></a>
<a id="schema_PatchedMCTEUpdate"></a>
<a id="tocSpatchedmcteupdate"></a>
<a id="tocspatchedmcteupdate"></a>

```json
{
  "content": "string",
  "media_url": "string",
  "show_on_profile": true
}

```

Write serializer for partially updating a manually-created timeline event.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|content|string|false|none|none|
|media_url|string¦null|false|none|none|
|show_on_profile|boolean|false|none|none|

<h2 id="tocS_PatchedPrPUpdate">PatchedPrPUpdate</h2>
<!-- backwards compatibility -->
<a id="schemapatchedprpupdate"></a>
<a id="schema_PatchedPrPUpdate"></a>
<a id="tocSpatchedprpupdate"></a>
<a id="tocspatchedprpupdate"></a>

```json
{
  "content": "string",
  "event_type": "achievement",
  "media_url": "string"
}

```

Write serializer for partially updating a profile post.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|content|string|false|none|none|
|event_type|[EventTypeEnum](#schemaeventtypeenum)|false|none|* `achievement` - achievement<br>* `social` - social<br>* `progress` - progress|
|media_url|string¦null|false|none|none|

<h2 id="tocS_PatchedProfileUpdate">PatchedProfileUpdate</h2>
<!-- backwards compatibility -->
<a id="schemapatchedprofileupdate"></a>
<a id="schema_PatchedProfileUpdate"></a>
<a id="tocSpatchedprofileupdate"></a>
<a id="tocspatchedprofileupdate"></a>

```json
{
  "username": "string",
  "display_name": "string",
  "bio": "string",
  "picture_url": "http://example.com",
  "title": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "share_precise_location": true,
  "show_initials_only": true,
  "skills": [
    "string"
  ],
  "linkedin_url": "http://example.com"
}

```

Partial update serializer for authenticated user's profile.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|username|string|false|none|none|
|display_name|string|false|none|none|
|bio|string|false|none|none|
|picture_url|string(uri)|false|none|none|
|title|string|false|none|none|
|location|object¦null|false|none|none|
|» latitude|number(float)|false|none|none|
|» longitude|number(float)|false|none|none|
|share_precise_location|boolean|false|none|none|
|show_initials_only|boolean|false|none|none|
|skills|[string]|false|none|none|
|linkedin_url|string(uri)|false|none|none|

<h2 id="tocS_PatchedProfileUsernameUpdate">PatchedProfileUsernameUpdate</h2>
<!-- backwards compatibility -->
<a id="schemapatchedprofileusernameupdate"></a>
<a id="schema_PatchedProfileUsernameUpdate"></a>
<a id="tocSpatchedprofileusernameupdate"></a>
<a id="tocspatchedprofileusernameupdate"></a>

```json
{
  "username": "string"
}

```

Dedicated serializer for updating only the username.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|username|string|false|none|none|

<h2 id="tocS_PatchedReportResolve">PatchedReportResolve</h2>
<!-- backwards compatibility -->
<a id="schemapatchedreportresolve"></a>
<a id="schema_PatchedReportResolve"></a>
<a id="tocSpatchedreportresolve"></a>
<a id="tocspatchedreportresolve"></a>

```json
{
  "status": "OPEN",
  "resolution_note": ""
}

```

Serializer for admin to resolve/dismiss a report.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|[ReportStatusEnum](#schemareportstatusenum)|false|none|* `OPEN` - Open<br>* `IN_REVIEW` - In Review<br>* `RESOLVED` - Resolved<br>* `DISMISSED` - Dismissed|
|resolution_note|string|false|none|none|

<h2 id="tocS_PatchedUserAppUsageModeUpdate">PatchedUserAppUsageModeUpdate</h2>
<!-- backwards compatibility -->
<a id="schemapatcheduserappusagemodeupdate"></a>
<a id="schema_PatchedUserAppUsageModeUpdate"></a>
<a id="tocSpatcheduserappusagemodeupdate"></a>
<a id="tocspatcheduserappusagemodeupdate"></a>

```json
{
  "app_usage_mode": "MENTEE"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|app_usage_mode|any|false|none|none|

oneOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[AppUsageModeEnum](#schemaappusagemodeenum)|false|none|* `MENTEE` - Mentee<br>* `MENTOR` - Mentor<br>* `ADMIN` - Admin|

xor

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[BlankEnum](#schemablankenum)|false|none|none|

xor

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[NullEnum](#schemanullenum)|false|none|none|

<h2 id="tocS_PatchedWorkshopAttendanceUpdate">PatchedWorkshopAttendanceUpdate</h2>
<!-- backwards compatibility -->
<a id="schemapatchedworkshopattendanceupdate"></a>
<a id="schema_PatchedWorkshopAttendanceUpdate"></a>
<a id="tocSpatchedworkshopattendanceupdate"></a>
<a id="tocspatchedworkshopattendanceupdate"></a>

```json
{
  "show_on_profile": true,
  "title": "string",
  "description": "string",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 1,
  "status": "SCHEDULED"
}

```

Write serializer for profile-scoped attendance updates.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|show_on_profile|boolean|false|none|none|
|title|string|false|none|none|
|description|string|false|none|none|
|scheduled_at|string(date-time)|false|none|none|
|end_at|string(date-time)|false|none|none|
|max_participants|integer|false|none|none|
|status|[WorkshopStatusEnum](#schemaworkshopstatusenum)|false|none|* `SCHEDULED` - Scheduled<br>* `COMPLETED` - Completed<br>* `CANCELLED` - Cancelled|

<h2 id="tocS_PatchedWorkshopParticipantCreate">PatchedWorkshopParticipantCreate</h2>
<!-- backwards compatibility -->
<a id="schemapatchedworkshopparticipantcreate"></a>
<a id="schema_PatchedWorkshopParticipantCreate"></a>
<a id="tocSpatchedworkshopparticipantcreate"></a>
<a id="tocspatchedworkshopparticipantcreate"></a>

```json
{
  "show_on_profile": false
}

```

Write serializer for updating participant visibility preferences.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|show_on_profile|boolean|false|none|none|

<h2 id="tocS_PatchedWorkshopUpdate">PatchedWorkshopUpdate</h2>
<!-- backwards compatibility -->
<a id="schemapatchedworkshopupdate"></a>
<a id="schema_PatchedWorkshopUpdate"></a>
<a id="tocSpatchedworkshopupdate"></a>
<a id="tocspatchedworkshopupdate"></a>

```json
{
  "title": "string",
  "description": "string",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 1,
  "status": "SCHEDULED"
}

```

Write serializer for updating a workshop.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|title|string|false|none|none|
|description|string|false|none|none|
|scheduled_at|string(date-time)|false|none|none|
|end_at|string(date-time)|false|none|none|
|max_participants|integer|false|none|none|
|status|[WorkshopStatusEnum](#schemaworkshopstatusenum)|false|none|* `SCHEDULED` - Scheduled<br>* `COMPLETED` - Completed<br>* `CANCELLED` - Cancelled|

<h2 id="tocS_PrPCreate">PrPCreate</h2>
<!-- backwards compatibility -->
<a id="schemaprpcreate"></a>
<a id="schema_PrPCreate"></a>
<a id="tocSprpcreate"></a>
<a id="tocsprpcreate"></a>

```json
{
  "event_type": "achievement",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z"
}

```

Write serializer for creating a profile post (PrP).

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|event_type|[EventTypeEnum](#schemaeventtypeenum)|true|none|* `achievement` - achievement<br>* `social` - social<br>* `progress` - progress|
|content|string|true|none|none|
|media_url|string¦null|false|none|none|
|timestamp|string(date-time)¦null|false|none|none|

<h2 id="tocS_ProfilePost">ProfilePost</h2>
<!-- backwards compatibility -->
<a id="schemaprofilepost"></a>
<a id="schema_ProfilePost"></a>
<a id="tocSprofilepost"></a>
<a id="tocsprofilepost"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "source_id": "string",
  "category": "string",
  "event_type": "string",
  "content": "string",
  "media_url": "string",
  "timestamp": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "last_edited": "2019-08-24T14:15:22Z",
  "show_on_profile": true,
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_name": "string",
  "community_slug": "string",
  "tagged_users": [
    {
      "user_id": "a169451c-8525-4352-b8ca-070dd449a1a5",
      "username": "string"
    }
  ],
  "actor_role": "string",
  "mentorship_partner": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "http://example.com",
    "title": "string",
    "show_initials_only": true
  }
}

```

Read serializer for profile feed items (PrP, visible MCTE, and visible CoP).

``community_id``, ``community_name``, ``community_slug``, and ``tagged_users`` are
populated only for CoP posts. ``community_name`` and ``community_slug`` are fetched
live; if the community has been deleted they fall back to snapshotted values in
``payload`` at creation time. ``tagged_users``
is a list of ``{user_id, username}`` dicts; usernames are snapshots captured at
tag-time and fall back to the stored snapshot if a user was later deleted.
``mentorship_partner`` is populated only for MCTE posts and contains the username of
the mentorship partner (mentor or mentee, depending on the author's role).
Clients can use ``community_id`` to navigate to ``/api/profiles/tags/{community_id}/`` or link
to the community feed at ``/api/profiles/tags/{community_id}/posts/``.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|source_id|string|true|read-only|none|
|category|string|true|read-only|none|
|event_type|string|true|read-only|none|
|content|string|true|read-only|none|
|media_url|string¦null|true|read-only|none|
|timestamp|string(date-time)|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|
|last_edited|string(date-time)¦null|true|read-only|none|
|show_on_profile|boolean|true|read-only|none|
|community_id|string(uuid)¦null|true|read-only|none|
|community_name|string¦null|true|read-only|none|
|community_slug|string¦null|true|read-only|none|
|tagged_users|[object]¦null|true|read-only|none|
|» user_id|string(uuid)|false|none|none|
|» username|string|false|none|none|
|actor_role|string|true|read-only|none|
|mentorship_partner|string¦null|true|read-only|none|
|author|[ProfilePostAuthor](#schemaprofilepostauthor)|true|read-only|Compact profile representation for profile post responses.|

<h2 id="tocS_ProfilePostAuthor">ProfilePostAuthor</h2>
<!-- backwards compatibility -->
<a id="schemaprofilepostauthor"></a>
<a id="schema_ProfilePostAuthor"></a>
<a id="tocSprofilepostauthor"></a>
<a id="tocsprofilepostauthor"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "string",
  "display_name": "string",
  "picture_url": "http://example.com",
  "title": "string",
  "show_initials_only": true
}

```

Compact profile representation for profile post responses.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|username|string|true|read-only|none|
|display_name|string|true|read-only|Return display name or initials based on 'show_initials_only' setting.|
|picture_url|string(uri)|true|read-only|Return uploaded picture URL or external URL fallback, respecting privacy.|
|title|string|true|read-only|none|
|show_initials_only|boolean|true|read-only|none|

<h2 id="tocS_ProfilePostFeed">ProfilePostFeed</h2>
<!-- backwards compatibility -->
<a id="schemaprofilepostfeed"></a>
<a id="schema_ProfilePostFeed"></a>
<a id="tocSprofilepostfeed"></a>
<a id="tocsprofilepostfeed"></a>

```json
{
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "source_id": "string",
      "category": "string",
      "event_type": "string",
      "content": "string",
      "media_url": "string",
      "timestamp": "2019-08-24T14:15:22Z",
      "created_at": "2019-08-24T14:15:22Z",
      "last_edited": "2019-08-24T14:15:22Z",
      "show_on_profile": true,
      "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
      "community_name": "string",
      "community_slug": "string",
      "tagged_users": [
        {
          "user_id": "a169451c-8525-4352-b8ca-070dd449a1a5",
          "username": "string"
        }
      ],
      "actor_role": "string",
      "mentorship_partner": "string",
      "author": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "http://example.com",
        "title": "string",
        "show_initials_only": true
      }
    }
  ]
}

```

Paginated response wrapper for profile posts feed.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|true|read-only|none|
|offset|integer|true|read-only|none|
|limit|integer|true|read-only|none|
|results|[[ProfilePost](#schemaprofilepost)]|true|read-only|[Read serializer for profile feed items (PrP, visible MCTE, and visible CoP).<br><br>``community_id``, ``community_name``, ``community_slug``, and ``tagged_users`` are<br>populated only for CoP posts. ``community_name`` and ``community_slug`` are fetched<br>live; if the community has been deleted they fall back to snapshotted values in<br>``payload`` at creation time. ``tagged_users``<br>is a list of ``{user_id, username}`` dicts; usernames are snapshots captured at<br>tag-time and fall back to the stored snapshot if a user was later deleted.<br>``mentorship_partner`` is populated only for MCTE posts and contains the username of<br>the mentorship partner (mentor or mentee, depending on the author's role).<br>Clients can use ``community_id`` to navigate to ``/api/profiles/tags/{community_id}/`` or link<br>to the community feed at ``/api/profiles/tags/{community_id}/posts/``.]|

<h2 id="tocS_ProfileResponse">ProfileResponse</h2>
<!-- backwards compatibility -->
<a id="schemaprofileresponse"></a>
<a id="schema_ProfileResponse"></a>
<a id="tocSprofileresponse"></a>
<a id="tocsprofileresponse"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "string",
  "display_name": "string",
  "bio": "string",
  "picture_url": "http://example.com",
  "title": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "show_initials_only": true,
  "share_precise_location": true,
  "skills": [
    "string"
  ],
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "linkedin_url": "http://example.com",
  "audio_url": "http://example.com",
  "video_url": "http://example.com"
}

```

Fallback read serializer for profile data (when app_usage_mode is not set).

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|username|string|true|read-only|none|
|display_name|string|true|read-only|none|
|bio|string|true|read-only|none|
|picture_url|string(uri)|true|read-only|Return uploaded picture URL or external URL fallback, respecting privacy.|
|title|string|true|read-only|none|
|location|object¦null|true|read-only|none|
|» latitude|number(float)|false|none|none|
|» longitude|number(float)|false|none|none|
|show_initials_only|boolean|true|read-only|none|
|share_precise_location|boolean|true|read-only|none|
|skills|[string]|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|
|updated_at|string(date-time)|true|read-only|none|
|linkedin_url|string(uri)|true|read-only|none|
|audio_url|string(uri)|true|read-only|Return audio URL, respecting privacy.|
|video_url|string(uri)|true|read-only|Return video URL, respecting privacy.|

<h2 id="tocS_ProfileSummary">ProfileSummary</h2>
<!-- backwards compatibility -->
<a id="schemaprofilesummary"></a>
<a id="schema_ProfileSummary"></a>
<a id="tocSprofilesummary"></a>
<a id="tocsprofilesummary"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "string",
  "display_name": "string",
  "picture_url": "string",
  "title": "string"
}

```

Compact profile representation for embedding in request/match responses.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|username|string|true|read-only|none|
|display_name|string|true|read-only|none|
|picture_url|string|true|read-only|Return uploaded picture URL or external URL fallback.|
|title|string|true|read-only|none|

<h2 id="tocS_PublicMentorProfileSearchListResponse">PublicMentorProfileSearchListResponse</h2>
<!-- backwards compatibility -->
<a id="schemapublicmentorprofilesearchlistresponse"></a>
<a id="schema_PublicMentorProfileSearchListResponse"></a>
<a id="tocSpublicmentorprofilesearchlistresponse"></a>
<a id="tocspublicmentorprofilesearchlistresponse"></a>

```json
{
  "count": 0,
  "page": 0,
  "pageSize": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "string",
      "full_name": "string",
      "bio": "string",
      "picture_url": "http://example.com",
      "title": "string",
      "location": {
        "latitude": 0.1,
        "longitude": 0.1
      },
      "show_initials_only": true,
      "skills": [
        "string"
      ],
      "average_rating": "string",
      "review_count": 0,
      "total_mentee_count": 0,
      "is_overloaded": true,
      "distance_km": 0.1,
      "linkedin_url": "http://example.com",
      "audio_url": "http://example.com",
      "video_url": "http://example.com"
    }
  ]
}

```

Paginated response wrapper for public mentor discovery.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|true|none|none|
|page|integer|true|none|none|
|pageSize|integer|true|none|none|
|results|[[PublicMentorProfileSearchResult](#schemapublicmentorprofilesearchresult)]|true|none|[Public search result serializer for mentor discovery.<br><br>Notes:<br>- Enforces `show_initials_only` by replacing `full_name` with initials.]|

<h2 id="tocS_PublicMentorProfileSearchResult">PublicMentorProfileSearchResult</h2>
<!-- backwards compatibility -->
<a id="schemapublicmentorprofilesearchresult"></a>
<a id="schema_PublicMentorProfileSearchResult"></a>
<a id="tocSpublicmentorprofilesearchresult"></a>
<a id="tocspublicmentorprofilesearchresult"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "string",
  "full_name": "string",
  "bio": "string",
  "picture_url": "http://example.com",
  "title": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  },
  "show_initials_only": true,
  "skills": [
    "string"
  ],
  "average_rating": "string",
  "review_count": 0,
  "total_mentee_count": 0,
  "is_overloaded": true,
  "distance_km": 0.1,
  "linkedin_url": "http://example.com",
  "audio_url": "http://example.com",
  "video_url": "http://example.com"
}

```

Public search result serializer for mentor discovery.

Notes:
- Enforces `show_initials_only` by replacing `full_name` with initials.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|username|string|true|read-only|none|
|full_name|string|true|read-only|Return display name or initials based on 'show_initials_only' setting.|
|bio|string|true|read-only|none|
|picture_url|string(uri)|true|read-only|Return uploaded picture URL or external URL fallback, respecting privacy.|
|title|string|true|read-only|none|
|location|object¦null|true|read-only|none|
|» latitude|number(float)|false|none|none|
|» longitude|number(float)|false|none|none|
|show_initials_only|boolean|true|read-only|none|
|skills|[string]|true|read-only|none|
|average_rating|string(decimal)|true|read-only|none|
|review_count|integer|true|read-only|none|
|total_mentee_count|integer|true|read-only|none|
|is_overloaded|boolean|true|read-only|Return True when active matches meet or exceed the threshold.|
|distance_km|number(float)|true|read-only|Return distance annotated by the view.|
|linkedin_url|string(uri)|true|read-only|none|
|audio_url|string(uri)|true|read-only|Return audio URL, respecting privacy.|
|video_url|string(uri)|true|read-only|Return video URL, respecting privacy.|

<h2 id="tocS_PublicProfileReview">PublicProfileReview</h2>
<!-- backwards compatibility -->
<a id="schemapublicprofilereview"></a>
<a id="schema_PublicProfileReview"></a>
<a id="tocSpublicprofilereview"></a>
<a id="tocspublicprofilereview"></a>

```json
{
  "rating": 0,
  "text": "string",
  "created_at": "2019-08-24T14:15:22Z"
}

```

Public-facing text review payload for profile pages.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|rating|integer|true|none|none|
|text|string|true|none|none|
|created_at|string(date-time)|true|none|none|

<h2 id="tocS_PublicProfileReviewListResponse">PublicProfileReviewListResponse</h2>
<!-- backwards compatibility -->
<a id="schemapublicprofilereviewlistresponse"></a>
<a id="schema_PublicProfileReviewListResponse"></a>
<a id="tocSpublicprofilereviewlistresponse"></a>
<a id="tocspublicprofilereviewlistresponse"></a>

```json
{
  "count": 0,
  "page": 0,
  "pageSize": 0,
  "results": [
    {
      "rating": 0,
      "text": "string",
      "created_at": "2019-08-24T14:15:22Z"
    }
  ]
}

```

Paginated response for public profile reviews endpoint.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|true|none|none|
|page|integer|true|none|none|
|pageSize|integer|true|none|none|
|results|[[PublicProfileReview](#schemapublicprofilereview)]|true|none|[Public-facing text review payload for profile pages.]|

<h2 id="tocS_ReasonEnum">ReasonEnum</h2>
<!-- backwards compatibility -->
<a id="schemareasonenum"></a>
<a id="schema_ReasonEnum"></a>
<a id="tocSreasonenum"></a>
<a id="tocsreasonenum"></a>

```json
"SPAM"

```

* `SPAM` - SPAM
* `HARASSMENT` - HARASSMENT
* `INAPPROPRIATE_CONTENT` - INAPPROPRIATE_CONTENT
* `OTHER` - OTHER

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `SPAM` - SPAM<br>* `HARASSMENT` - HARASSMENT<br>* `INAPPROPRIATE_CONTENT` - INAPPROPRIATE_CONTENT<br>* `OTHER` - OTHER|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|SPAM|
|*anonymous*|HARASSMENT|
|*anonymous*|INAPPROPRIATE_CONTENT|
|*anonymous*|OTHER|

<h2 id="tocS_Register">Register</h2>
<!-- backwards compatibility -->
<a id="schemaregister"></a>
<a id="schema_Register"></a>
<a id="tocSregister"></a>
<a id="tocsregister"></a>

```json
{
  "email": "user@example.com",
  "password": "stringst",
  "confirm_password": "string",
  "location": {
    "latitude": 0.1,
    "longitude": 0.1
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string(email)|true|none|none|
|password|string|true|write-only|none|
|confirm_password|string|true|write-only|none|
|location|object¦null|false|write-only|none|
|» latitude|number(float)|false|none|none|
|» longitude|number(float)|false|none|none|

<h2 id="tocS_ReportCreate">ReportCreate</h2>
<!-- backwards compatibility -->
<a id="schemareportcreate"></a>
<a id="schema_ReportCreate"></a>
<a id="tocSreportcreate"></a>
<a id="tocsreportcreate"></a>

```json
{
  "reported_user_id": "f916fbd7-b6fb-4fd7-9d37-bd9182c4dbce",
  "reported_username": "string",
  "reason": "SPAM",
  "description": "",
  "related_message_id": "41c0c21c-e79c-4881-b9dd-0d57318658fa"
}

```

Serializer for users to submit a report.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|reported_user_id|string(uuid)|false|none|none|
|reported_username|string|false|none|none|
|reason|[ReasonEnum](#schemareasonenum)|true|none|* `SPAM` - SPAM<br>* `HARASSMENT` - HARASSMENT<br>* `INAPPROPRIATE_CONTENT` - INAPPROPRIATE_CONTENT<br>* `OTHER` - OTHER|
|description|string|false|none|none|
|related_message_id|string(uuid)¦null|false|none|none|

<h2 id="tocS_ReportList">ReportList</h2>
<!-- backwards compatibility -->
<a id="schemareportlist"></a>
<a id="schema_ReportList"></a>
<a id="tocSreportlist"></a>
<a id="tocsreportlist"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "submitted_by": {
    "property1": null,
    "property2": null
  },
  "reported_user": {
    "property1": null,
    "property2": null
  },
  "reason": "string",
  "description": "string",
  "status": "string",
  "resolution_note": "string",
  "resolved_by": {
    "property1": null,
    "property2": null
  },
  "created_at": "2019-08-24T14:15:22Z",
  "resolved_at": "2019-08-24T14:15:22Z"
}

```

Read-only serializer for listing reports.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|none|none|
|submitted_by|object|true|read-only|none|
|» **additionalProperties**|any|false|none|none|
|reported_user|object|true|read-only|none|
|» **additionalProperties**|any|false|none|none|
|reason|string|true|none|none|
|description|string|true|none|none|
|status|string|true|none|none|
|resolution_note|string|true|none|none|
|resolved_by|object|true|read-only|none|
|» **additionalProperties**|any|false|none|none|
|created_at|string(date-time)|true|none|none|
|resolved_at|string(date-time)|true|none|none|

<h2 id="tocS_ReportStatusEnum">ReportStatusEnum</h2>
<!-- backwards compatibility -->
<a id="schemareportstatusenum"></a>
<a id="schema_ReportStatusEnum"></a>
<a id="tocSreportstatusenum"></a>
<a id="tocsreportstatusenum"></a>

```json
"OPEN"

```

* `OPEN` - Open
* `IN_REVIEW` - In Review
* `RESOLVED` - Resolved
* `DISMISSED` - Dismissed

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `OPEN` - Open<br>* `IN_REVIEW` - In Review<br>* `RESOLVED` - Resolved<br>* `DISMISSED` - Dismissed|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|OPEN|
|*anonymous*|IN_REVIEW|
|*anonymous*|RESOLVED|
|*anonymous*|DISMISSED|

<h2 id="tocS_RescheduleSession">RescheduleSession</h2>
<!-- backwards compatibility -->
<a id="schemareschedulesession"></a>
<a id="schema_RescheduleSession"></a>
<a id="tocSreschedulesession"></a>
<a id="tocsreschedulesession"></a>

```json
{
  "new_slot_id": "b8edf5f2-7159-4e28-b148-64e4c515aab0"
}

```

Write serializer for rescheduling a session to a new availability slot.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|new_slot_id|string(uuid)|true|none|none|

<h2 id="tocS_ResetPassword">ResetPassword</h2>
<!-- backwards compatibility -->
<a id="schemaresetpassword"></a>
<a id="schema_ResetPassword"></a>
<a id="tocSresetpassword"></a>
<a id="tocsresetpassword"></a>

```json
{
  "token": "string",
  "new_password": "stringst",
  "confirm_password": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|token|string|true|write-only|none|
|new_password|string|true|write-only|none|
|confirm_password|string|true|write-only|none|

<h2 id="tocS_RespondToRequest">RespondToRequest</h2>
<!-- backwards compatibility -->
<a id="schemarespondtorequest"></a>
<a id="schema_RespondToRequest"></a>
<a id="tocSrespondtorequest"></a>
<a id="tocsrespondtorequest"></a>

```json
{
  "action": "accept"
}

```

Write serializer for accepting or rejecting a pending mentorship request.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|action|[ActionEnum](#schemaactionenum)|true|none|* `accept` - accept<br>* `reject` - reject|

<h2 id="tocS_RoleEnum">RoleEnum</h2>
<!-- backwards compatibility -->
<a id="schemaroleenum"></a>
<a id="schema_RoleEnum"></a>
<a id="tocSroleenum"></a>
<a id="tocsroleenum"></a>

```json
"GUEST"

```

* `GUEST` - Guest
* `USER` - User
* `ADMIN` - Admin

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `GUEST` - Guest<br>* `USER` - User<br>* `ADMIN` - Admin|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|GUEST|
|*anonymous*|USER|
|*anonymous*|ADMIN|

<h2 id="tocS_Skill">Skill</h2>
<!-- backwards compatibility -->
<a id="schemaskill"></a>
<a id="schema_Skill"></a>
<a id="tocSskill"></a>
<a id="tocsskill"></a>

```json
{
  "id": 0,
  "name": "string"
}

```

Read serializer for skills.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|read-only|none|
|name|string|true|read-only|none|

<h2 id="tocS_TaggableUser">TaggableUser</h2>
<!-- backwards compatibility -->
<a id="schemataggableuser"></a>
<a id="schema_TaggableUser"></a>
<a id="tocStaggableuser"></a>
<a id="tocstaggableuser"></a>

```json
{
  "username": "string",
  "display_name": "string"
}

```

Response item for a user taggable in a community post.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|username|string|true|read-only|none|
|display_name|string|true|read-only|none|

<h2 id="tocS_TaggableUsersResponse">TaggableUsersResponse</h2>
<!-- backwards compatibility -->
<a id="schemataggableusersresponse"></a>
<a id="schema_TaggableUsersResponse"></a>
<a id="tocStaggableusersresponse"></a>
<a id="tocstaggableusersresponse"></a>

```json
{
  "count": 0,
  "results": [
    {
      "username": "string",
      "display_name": "string"
    }
  ]
}

```

Response wrapper for taggable users in a community.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|true|read-only|none|
|results|[[TaggableUser](#schemataggableuser)]|true|read-only|[Response item for a user taggable in a community post.]|

<h2 id="tocS_TypeEnum">TypeEnum</h2>
<!-- backwards compatibility -->
<a id="schematypeenum"></a>
<a id="schema_TypeEnum"></a>
<a id="tocStypeenum"></a>
<a id="tocstypeenum"></a>

```json
"new_mentorship_request"

```

* `new_mentorship_request` - New Mentorship Request
* `mentorship_request_rejected` - Mentorship Request Rejected
* `new_match` - New Match
* `slot_booked` - Slot Booked
* `session_canceled` - Session Canceled
* `session_rescheduled` - Session Rescheduled
* `match_deactivated` - Match Deactivated
* `new_message` - New Message
* `new_feedback_available` - New Feedback Available
* `tag_new_member` - Tag New Member
* `tag_description_updated` - Tag Description Updated
* `tag_deleted` - Tag Deleted
* `tag_matches_interest` - Tag Matches Interest
* `report_resolved` - Report Resolved
* `workshop_cancelled` - Workshop Cancelled
* `workshop_rescheduled` - Workshop Rescheduled

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `new_mentorship_request` - New Mentorship Request<br>* `mentorship_request_rejected` - Mentorship Request Rejected<br>* `new_match` - New Match<br>* `slot_booked` - Slot Booked<br>* `session_canceled` - Session Canceled<br>* `session_rescheduled` - Session Rescheduled<br>* `match_deactivated` - Match Deactivated<br>* `new_message` - New Message<br>* `new_feedback_available` - New Feedback Available<br>* `tag_new_member` - Tag New Member<br>* `tag_description_updated` - Tag Description Updated<br>* `tag_deleted` - Tag Deleted<br>* `tag_matches_interest` - Tag Matches Interest<br>* `report_resolved` - Report Resolved<br>* `workshop_cancelled` - Workshop Cancelled<br>* `workshop_rescheduled` - Workshop Rescheduled|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|new_mentorship_request|
|*anonymous*|mentorship_request_rejected|
|*anonymous*|new_match|
|*anonymous*|slot_booked|
|*anonymous*|session_canceled|
|*anonymous*|session_rescheduled|
|*anonymous*|match_deactivated|
|*anonymous*|new_message|
|*anonymous*|new_feedback_available|
|*anonymous*|tag_new_member|
|*anonymous*|tag_description_updated|
|*anonymous*|tag_deleted|
|*anonymous*|tag_matches_interest|
|*anonymous*|report_resolved|
|*anonymous*|workshop_cancelled|
|*anonymous*|workshop_rescheduled|

<h2 id="tocS_UserResponse">UserResponse</h2>
<!-- backwards compatibility -->
<a id="schemauserresponse"></a>
<a id="schema_UserResponse"></a>
<a id="tocSuserresponse"></a>
<a id="tocsuserresponse"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "email": "user@example.com",
  "username": "string",
  "display_name": "string",
  "picture_url": "string",
  "role": "GUEST",
  "auth_provider": "LOCAL",
  "app_usage_mode": "MENTEE",
  "is_active": true,
  "is_email_verified": true,
  "created_at": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|email|string(email)|true|read-only|none|
|username|string|true|read-only|none|
|display_name|string|true|read-only|none|
|picture_url|string|true|read-only|none|
|role|[RoleEnum](#schemaroleenum)|true|read-only|* `GUEST` - Guest<br>* `USER` - User<br>* `ADMIN` - Admin|
|auth_provider|[AuthProviderEnum](#schemaauthproviderenum)|true|read-only|* `LOCAL` - Local<br>* `GOOGLE` - Google|
|app_usage_mode|any|true|read-only|none|

oneOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[AppUsageModeEnum](#schemaappusagemodeenum)|false|none|* `MENTEE` - Mentee<br>* `MENTOR` - Mentor<br>* `ADMIN` - Admin|

xor

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[NullEnum](#schemanullenum)|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|is_active|boolean|true|read-only|none|
|is_email_verified|boolean|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|

<h2 id="tocS_WorkshopAttendanceFeed">WorkshopAttendanceFeed</h2>
<!-- backwards compatibility -->
<a id="schemaworkshopattendancefeed"></a>
<a id="schema_WorkshopAttendanceFeed"></a>
<a id="tocSworkshopattendancefeed"></a>
<a id="tocsworkshopattendancefeed"></a>

```json
{
  "count": 0,
  "attending_count": 0,
  "attended_count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "workshop_id": "6ad19c29-4a41-427e-9b62-6b5397b85788",
      "workshop_title": "string",
      "workshop_description": "string",
      "workshop_status": "string",
      "workshop_scheduled_at": "2019-08-24T14:15:22Z",
      "workshop_end_at": "2019-08-24T14:15:22Z",
      "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
      "community_name": "string",
      "author": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "string",
        "title": "string"
      },
      "joined_at": "2019-08-24T14:15:22Z",
      "show_on_profile": true,
      "attendance_status": "string"
    }
  ]
}

```

Paginated envelope for profile workshop attendance responses.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|true|read-only|none|
|attending_count|integer|true|read-only|none|
|attended_count|integer|true|read-only|none|
|offset|integer|true|read-only|none|
|limit|integer|true|read-only|none|
|results|[[WorkshopAttendanceItem](#schemaworkshopattendanceitem)]|true|read-only|[Profile-facing serializer for one workshop attendance item.]|

<h2 id="tocS_WorkshopAttendanceItem">WorkshopAttendanceItem</h2>
<!-- backwards compatibility -->
<a id="schemaworkshopattendanceitem"></a>
<a id="schema_WorkshopAttendanceItem"></a>
<a id="tocSworkshopattendanceitem"></a>
<a id="tocsworkshopattendanceitem"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "workshop_id": "6ad19c29-4a41-427e-9b62-6b5397b85788",
  "workshop_title": "string",
  "workshop_description": "string",
  "workshop_status": "string",
  "workshop_scheduled_at": "2019-08-24T14:15:22Z",
  "workshop_end_at": "2019-08-24T14:15:22Z",
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_name": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "joined_at": "2019-08-24T14:15:22Z",
  "show_on_profile": true,
  "attendance_status": "string"
}

```

Profile-facing serializer for one workshop attendance item.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|workshop_id|string(uuid)|true|read-only|none|
|workshop_title|string|true|read-only|none|
|workshop_description|string|true|read-only|none|
|workshop_status|string|true|read-only|none|
|workshop_scheduled_at|string(date-time)|true|read-only|none|
|workshop_end_at|string(date-time)|true|read-only|none|
|community_id|string(uuid)|true|read-only|none|
|community_name|string|true|read-only|none|
|author|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|joined_at|string(date-time)|true|read-only|none|
|show_on_profile|boolean|true|read-only|none|
|attendance_status|string|true|read-only|Return attending when workshop is upcoming/ongoing, otherwise attended.|

<h2 id="tocS_WorkshopCreate">WorkshopCreate</h2>
<!-- backwards compatibility -->
<a id="schemaworkshopcreate"></a>
<a id="schema_WorkshopCreate"></a>
<a id="tocSworkshopcreate"></a>
<a id="tocsworkshopcreate"></a>

```json
{
  "title": "string",
  "description": "",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 1
}

```

Write serializer for creating a new workshop.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|title|string|true|none|none|
|description|string|false|none|none|
|scheduled_at|string(date-time)|true|none|none|
|end_at|string(date-time)|true|none|none|
|max_participants|integer|true|none|none|

<h2 id="tocS_WorkshopDetail">WorkshopDetail</h2>
<!-- backwards compatibility -->
<a id="schemaworkshopdetail"></a>
<a id="schema_WorkshopDetail"></a>
<a id="tocSworkshopdetail"></a>
<a id="tocsworkshopdetail"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_name": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "title": "string",
  "description": "string",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 0,
  "participant_count": 0,
  "is_full": true,
  "participants": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "participant": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "string",
        "title": "string"
      },
      "joined_at": "2019-08-24T14:15:22Z",
      "show_on_profile": true
    }
  ],
  "status": "SCHEDULED",
  "current_user_enrolled": true,
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}

```

Detail view serializer for workshop with full nested objects.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|community_id|string(uuid)|true|read-only|none|
|community_name|string|true|read-only|none|
|author|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|title|string|true|read-only|none|
|description|string|true|read-only|none|
|scheduled_at|string(date-time)|true|read-only|none|
|end_at|string(date-time)|true|read-only|none|
|max_participants|integer|true|read-only|none|
|participant_count|integer|true|read-only|Return current number of enrolled participants.|
|is_full|boolean|true|read-only|Return whether workshop has reached max capacity.|
|participants|[[WorkshopParticipant](#schemaworkshopparticipant)]|true|read-only|[Read serializer for workshop participants.]|
|status|[WorkshopStatusEnum](#schemaworkshopstatusenum)|true|read-only|* `SCHEDULED` - Scheduled<br>* `COMPLETED` - Completed<br>* `CANCELLED` - Cancelled|
|current_user_enrolled|boolean|true|read-only|Return whether authenticated user is enrolled.|
|created_at|string(date-time)|true|read-only|none|
|updated_at|string(date-time)|true|read-only|none|

<h2 id="tocS_WorkshopFeed">WorkshopFeed</h2>
<!-- backwards compatibility -->
<a id="schemaworkshopfeed"></a>
<a id="schema_WorkshopFeed"></a>
<a id="tocSworkshopfeed"></a>
<a id="tocsworkshopfeed"></a>

```json
{
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
      "community_name": "string",
      "author": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "string",
        "title": "string"
      },
      "title": "string",
      "description": "string",
      "scheduled_at": "2019-08-24T14:15:22Z",
      "end_at": "2019-08-24T14:15:22Z",
      "max_participants": 0,
      "participant_count": 0,
      "is_full": true,
      "status": "SCHEDULED",
      "current_user_enrolled": true,
      "created_at": "2019-08-24T14:15:22Z",
      "updated_at": "2019-08-24T14:15:22Z"
    }
  ]
}

```

Read serializer for paginated workshop list envelope.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|true|read-only|none|
|offset|integer|true|read-only|none|
|limit|integer|true|read-only|none|
|results|[[WorkshopList](#schemaworkshoplist)]|true|read-only|[List view serializer for workshops in community feed.]|

<h2 id="tocS_WorkshopList">WorkshopList</h2>
<!-- backwards compatibility -->
<a id="schemaworkshoplist"></a>
<a id="schema_WorkshopList"></a>
<a id="tocSworkshoplist"></a>
<a id="tocsworkshoplist"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "community_id": "1a72b3af-ade2-4625-b11e-680862805548",
  "community_name": "string",
  "author": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "title": "string",
  "description": "string",
  "scheduled_at": "2019-08-24T14:15:22Z",
  "end_at": "2019-08-24T14:15:22Z",
  "max_participants": 0,
  "participant_count": 0,
  "is_full": true,
  "status": "SCHEDULED",
  "current_user_enrolled": true,
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z"
}

```

List view serializer for workshops in community feed.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|community_id|string(uuid)|true|read-only|none|
|community_name|string|true|read-only|none|
|author|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|title|string|true|read-only|none|
|description|string|true|read-only|none|
|scheduled_at|string(date-time)|true|read-only|none|
|end_at|string(date-time)|true|read-only|none|
|max_participants|integer|true|read-only|none|
|participant_count|integer|true|read-only|Return current number of enrolled participants.|
|is_full|boolean|true|read-only|Return whether workshop has reached max capacity.|
|status|[WorkshopStatusEnum](#schemaworkshopstatusenum)|true|read-only|* `SCHEDULED` - Scheduled<br>* `COMPLETED` - Completed<br>* `CANCELLED` - Cancelled|
|current_user_enrolled|boolean|true|read-only|Return whether authenticated user is enrolled.|
|created_at|string(date-time)|true|read-only|none|
|updated_at|string(date-time)|true|read-only|none|

<h2 id="tocS_WorkshopParticipant">WorkshopParticipant</h2>
<!-- backwards compatibility -->
<a id="schemaworkshopparticipant"></a>
<a id="schema_WorkshopParticipant"></a>
<a id="tocSworkshopparticipant"></a>
<a id="tocsworkshopparticipant"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "participant": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "string",
    "display_name": "string",
    "picture_url": "string",
    "title": "string"
  },
  "joined_at": "2019-08-24T14:15:22Z",
  "show_on_profile": true
}

```

Read serializer for workshop participants.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|read-only|none|
|participant|[ProfileSummary](#schemaprofilesummary)|true|read-only|Compact profile representation for embedding in request/match responses.|
|joined_at|string(date-time)|true|read-only|none|
|show_on_profile|boolean|true|read-only|none|

<h2 id="tocS_WorkshopParticipantCreate">WorkshopParticipantCreate</h2>
<!-- backwards compatibility -->
<a id="schemaworkshopparticipantcreate"></a>
<a id="schema_WorkshopParticipantCreate"></a>
<a id="tocSworkshopparticipantcreate"></a>
<a id="tocsworkshopparticipantcreate"></a>

```json
{
  "show_on_profile": false
}

```

Write serializer for updating participant visibility preferences.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|show_on_profile|boolean|false|none|none|

<h2 id="tocS_WorkshopParticipantFeed">WorkshopParticipantFeed</h2>
<!-- backwards compatibility -->
<a id="schemaworkshopparticipantfeed"></a>
<a id="schema_WorkshopParticipantFeed"></a>
<a id="tocSworkshopparticipantfeed"></a>
<a id="tocsworkshopparticipantfeed"></a>

```json
{
  "count": 0,
  "offset": 0,
  "limit": 0,
  "results": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "participant": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "string",
        "display_name": "string",
        "picture_url": "string",
        "title": "string"
      },
      "joined_at": "2019-08-24T14:15:22Z",
      "show_on_profile": true
    }
  ]
}

```

Read serializer for paginated workshop participant list envelope.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|true|read-only|none|
|offset|integer|true|read-only|none|
|limit|integer|true|read-only|none|
|results|[[WorkshopParticipant](#schemaworkshopparticipant)]|true|read-only|[Read serializer for workshop participants.]|

<h2 id="tocS_WorkshopStatusEnum">WorkshopStatusEnum</h2>
<!-- backwards compatibility -->
<a id="schemaworkshopstatusenum"></a>
<a id="schema_WorkshopStatusEnum"></a>
<a id="tocSworkshopstatusenum"></a>
<a id="tocsworkshopstatusenum"></a>

```json
"SCHEDULED"

```

* `SCHEDULED` - Scheduled
* `COMPLETED` - Completed
* `CANCELLED` - Cancelled

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `SCHEDULED` - Scheduled<br>* `COMPLETED` - Completed<br>* `CANCELLED` - Cancelled|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|SCHEDULED|
|*anonymous*|COMPLETED|
|*anonymous*|CANCELLED|

