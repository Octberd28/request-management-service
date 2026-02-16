# Request Management Microservice

Handles submission and approval of requests.
This microservice handles request submissions from users (gamers or department leaders) 
and the approval or rejection from the authorzed person. It also handles the status of
all requests.
Example:
requests.post("/requests",
              json={"department":"Youth",
                    "description":"Event approval"})

Example response:
[
 {"department":"Youth",
  "description":"Event",
  "status":"Pending"}

## Run
pip install -r requirements.txt
python app.py
