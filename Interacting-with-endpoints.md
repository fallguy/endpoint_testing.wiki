Queries: 
* GET - Reads
* PUT - Updates
* POST - Inserts New
* DELETE - Deletes 

Surveys:
* `awsmobile cloud-api invoke surveysCRUD GET /surveys`
* `awsmobile cloud-api invoke surveysCRUD POST /surveys '{"body": {"category": "happiness","widgets": "Mood Slider", "id": "1", "question": "Learn more Amplify"}}'`

Notifications:
* `awsmobile cloud-api invoke notifyCRUD GET /notify`
* `awsmobile cloud-api invoke notifyCRUD POST /notify '{"body": {[your fields and data here]}}'`

Wellness:
* `awsmobile cloud-api invoke wellnessCRUD GET /wellness`

Users:
* `awsmobile cloud-api invoke users GET /users`