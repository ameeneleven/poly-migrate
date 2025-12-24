# DOCUMENTATION

Polygon Migration Tool – Documentation
User Flows
 User Login: User submits credentials, backend validates and starts session.
 Fetch Problem from Polygon: User provides problem ID, backend calls Polygon API.
 Migrate Problem to DB: Metadata is saved to database.
 Migrate Test Cases to DB: Test cases are fetched and truncated before saving.
 Migrate Test Cases to Cloud: Full test cases are uploaded to cloud storage.
Data Models
 User
 Problem (unique slug)
 SampleTestCase
 ProblemTestCase
External Integrations
 Polygon API using API key authentication
 Cloud Storage with container-based organization