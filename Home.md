Welcome to the WebServerAndClient wiki!

# Correspondence between API calls and MQTT topics

## Ambulances

METHOD | API | METHOD | MQTT | Description
-------|-----|--------|------|------------
GET | api/ambulance/ | --- | --- | List of ambulances
POST | api/ambulance/ | --- | --- | Create new ambulance
GET | api/ambulance/{id}/ | SUB | ambulance/{id}/data | Get existing ambulance
PATCH/PUT | api/ambulance/{id}/ | PUB | user/{username}/ambulance/{id}/data | Modify existing ambulance

## Hospitals

METHOD | API | METHOD | MQTT | Description
-------|-----|--------|------|------------
GET | api/hospital/ | --- | --- | List of hospitals
POST | api/hospital/ | --- | --- | Create new hospital
GET | api/hospital/{id}/ | SUB | hospital/{id}/data | Get existing hospital
PATCH/PUT | api/hospital/{id}/ | PUB | user/{username}/hospital/{id}/data | Modify existing hospital

## Hospital Equipment

METHOD | API | METHOD | MQTT | Description
-------|-----|--------|------|------------
GET | api/hospital/{id}/equipment/ | --- | --- | List of hospital equipment
GET | api/hospital/{id}/equipment/{equipment__name}/ | SUB | hospital/{id}/equipment/{equipment__name}/data | Get existing hospital equipment
PATCH/PUT | api/hospital/{id}/equipment/{equipment__name}/ | PUB | user/{username}/hospital/{id}/equipment/{equipment__name}/data | Modify existing hospital equipment
GET | api/hospital/{id}/metadata/ | SUB | hospital/{id}/metadata | Hospital equipment metadata

## Profile

METHOD | API | METHOD | MQTT | Description
-------|-----|--------|------|------------
GET | api/user/{username}/profile/ | SUB | user/{username}/profile | List of hospital and ambulance permissions
