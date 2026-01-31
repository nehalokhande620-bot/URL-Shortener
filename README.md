# URL-Shortener
Product Design for infraCloud
anju-infracloud - anju-infracloud

# URL Shortener Project

This is a simple **URL Shortener service** built using Java (or your language) with REST APIs.

---

## Features

1. Accepts a URL via API and returns a shortened URL.
2. Returns the **same shortened URL** if the original URL is requested again.
3. Redirects users to the **original URL** when they access the short URL.
4. Provides a **metrics API** to show the top 3 most shortened domains.
5. Stores data **in-memory**.

---

## How to Run

### Prerequisites
- Java 8 installed (if Java)
- Maven
- IDE- Spring tool suite

### Steps

1. **Clone the repository**:
```bash
git clone https://github.com/nehalokhande620-bot/URL-Shortener.git

**###** Postman
http://localhost:8085/api/shorten

Request: JSON-POST

{
    "url": "https://www.udyam.in"
}

Response:

{
    "shortUrl": "http://localhost:8085/u/awyGiH"
}

http://localhost:8085/api/metrics/top-domains

Request: Get

Response:
{
    "www.udyam.gov": 1,
    "www.udyam.in": 1
}

