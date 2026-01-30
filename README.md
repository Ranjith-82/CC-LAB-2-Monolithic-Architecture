# CC Lab 2 – Monolithic Architecture

## Student Details
- Name: Ranjith Kumar V
- SRN: PES2UG23AM082
- Course: Cloud Computing Lab-02

## Description
This project demonstrates a Monolithic Architecture using a FastAPI-based fest management application.
All functionalities such as registration, login, events, my-events, and checkout are implemented in a
single codebase and deployed as one unit.

The lab demonstrates:
- Failure of a monolithic application due to a bug in one module
- Fixing the failure
- Load testing using Locust
- Performance optimization of `/events` and `/my-events` routes

## Technologies Used
- Python
- FastAPI
- SQLite
- Locust

## How to Run
```bash
pip install -r requirements.txt
python insert_events.py
python -m uvicorn main:app --reload
