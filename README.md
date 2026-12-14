LibSeat Booking Spike: Inline vs Queued Confirmation

A FastAPI spike for Assignment 3, Q3. It compares two ways of handling LibSeat's slow (~300 ms) booking confirmation step during the 8:00 am rush, against the scenario p95 ≤ 1 s for a booking request at peak.

Endpoint	What it does
POST /v1/bookings	Runs the 300 ms confirmation inside the request and returns {"status": "confirmed"}
POST /v2/bookings	Puts the booking on an in-memory queue and returns {"status": "received"} at once. A background worker thread runs the confirmation
GET /v2/bookings/{booking_id}	Returns a queued booking's current status
GET /v2/queue	Returns the number of bookings waiting in the queue

Request body for both booking endpoints:

json
{"student_id": 1, "seat_id": 5}
Files
File	Purpose
main.py	FastAPI app with both variants
locustfile.py	Locust load test with V1User and V2User classes
requirements.txt	Python dependencies
screenshots/	Locust results for each run
Setup

Requires Python 3.10 or later (tested on Python 3.14, Windows).

bash
python -m venv venv
# Windows (PowerShell)
.\venv\Scripts\Activate.ps1
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
Run the app
bash
uvicorn main:app --port 8000

Open http://localhost:8000/docs to try the endpoints manually.

Run the load tests

Keep the app running, then in a second terminal (with the venv activated):

bash
# Variant 1: confirmation inside the request
locust -f locustfile.py V1User --host http://localhost:8000

# Variant 2: queued confirmation
locust -f locustfile.py V2User --host http://localhost:8000

Open http://localhost:8089 and enter the settings below. Restart uvicorn between runs so each test starts with an empty queue.

Test settings (identical for every run)
Setting	Value
wait_time	between(1, 3) seconds
Spawn rate	10 users/s
Run time	2 minutes
Users	100, then 200
Server	1 uvicorn worker, same machine as Locust

Only one variable (the variant or the number of users) was changed per run.

To run without the web UI and save CSV results instead:

bash
locust -f locustfile.py V1User --host http://localhost:8000 --headless -u 100 -r 10 -t 2m --csv results_v1_100
Results
Variant	Users	Requests	Requests/s	Median	p95	Failures	Meets p95 ≤ 1 s?
v1 (inline)	100	5,025	43.6	310 ms	320 ms	0	Yes
v1 (inline)	200	7,915	88.2	310 ms	330 ms	0	Yes
v2 (queued)	100	3,112	50.8	6 ms	22 ms	0	Yes
v2 (queued)	200	11,049	98	7 ms	21 ms	0	Yes
Findings
Both variants met the 1 s scenario at 100 and 200 users, with 0 failures.
v1 stayed at a p95 of about 320–330 ms. FastAPI runs the sync endpoint in a thread pool (~40 threads, about 133 requests/s at 0.3 s each), which was not full at our peak of about 88 requests/s.
v2 replies about 15 times faster, but only with "received". One worker confirms about 3.3 bookings/s while about 98 arrive per second, so the queue keeps growing at peak.
Trade-offs of the queued variant
Delayed confirmation: the real confirmation can take minutes during the rush.
Lost work: the queue is in memory only, so a crash loses every booking still waiting.
Growing backlog: one worker cannot keep up at peak, so more workers are needed.
Late double-booking rejection: two students can both get "received" for one seat.
More to build: a status endpoint, notifications and monitoring of the queue.
AI use

The spike code and locustfile were generated with an AI code assistant (Claude Opus 5.5). The prompts and responses are included in the assignment report.
