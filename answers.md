# Task 1 — Classify and Handle PII Fields


| Field               | Type of PII             | Action                                 | Justification                                                                                                                        |
| ------------------- | ----------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **full_name**       | Direct PII              | **Drop / Pseudonymize**                | Directly identifies an individual. Not needed for analysis. If linking records is required, replace with a hashed ID.                |
| **email**           | Direct PII              | **Drop**                               | Highly sensitive and uniquely identifies a person. No analytical value for healthcare trends.                                        |
| **date_of_birth**   | Indirect PII            | **Mask (convert to age or age range)** | Can be used to identify individuals when combined with other data. Age range preserves analytical value while protecting privacy.    |
| **zip_code**        | Indirect PII            | **Mask (reduce precision)**            | Full ZIP code can enable re-identification. Keep only first 2–3 digits or general region.                                            |
| **job_title**       | Indirect PII            | **Keep / Generalize**                  | Not directly identifying alone, but may contribute to re-identification. Can be generalized (e.g., “Healthcare Worker”, “Engineer”). |
| **diagnosis_notes** | Sensitive Personal Data | **Pseudonymize / Clean**               | May contain personal identifiers inside free text. Remove names and identifiable info using NLP or regex before sharing.             |

# Task 2 — Audit the API Script for Ethical Compliance

## Violation 1: Hardcoding API Key

**Problem:**
The API key is exposed in the source code. This violates security best practices and may breach the API provider’s Terms of Service.

**Fix:** Use environment variables instead.

"""  
python Code

import os
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")  # Secure way

records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])

"""
# Violation 2: Excessive Data Collection & Permanent Storage

**Problem:**

- Fetching 100 pages without checking API limits may violate rate limits.
- Storing all raw data permanently (including PII) violates data minimization and privacy principles.

**Fix:**

- Respect API rate limits
- Store only necessary, anonymized data

"""     
python code

import time
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")

records = []

for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    
    if response.status_code != 200:
        break
    
    data = response.json()
    
    
    for record in data["results"]:
        cleaned_record = {
            "age": record.get("age"),
            "zip_prefix": str(record.get("zip_code"))[:3],
            "job_title": record.get("job_title"),
            "diagnosis_notes": record.get("diagnosis_notes")
        }
        records.append(cleaned_record)
    
    time.sleep(1)  # Respect rate limits
save_to_database(records)

"""

