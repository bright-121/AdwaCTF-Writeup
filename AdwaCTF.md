# CTF Journey 

## Challenge: Titan's Fall

### Target Account

`http://20.174.184.35:33416`

The main purpose of the challenge is bypassing authentication and querying the database, which can help us to find the flag.

## 1. Initial Reconnaissance

First, when I saw the target authentication interface, I tried to input some random email and password to see its response. It gave an error message which I hadn't seen before. Then I stopped trying and went to Developer Tools to find some clues.

I couldn't get any interesting clue about the bug, but I learned that the login page wasn't sending a request to the server.

After some struggle, I found the `robots.txt` file and got a clue:

```text
/backup/superset_config_2023.bak
```

The backup file gave me a lot of information about JWT, routing, and RBAC, which helped me find the bug more easily.


![Screenshot 1](attachments/screenshot-01.png)

## 2. Findings from the Backup File

From the findings and reconnaissance above, I got the following information:

- `jwt_algorithms (RS256, none)` — algorithm type.
- `jwt_validate_claims (tid, aud, app id, upn)` — payload information.
- `jwt_sig_verify = false` — indicates that the server does not verify using a signature.
***
![Screenshot 2](attachments/screenshot-02.png)
## 3. API Documentation Discovery

After finding the above information, I was still looking for other information. I decided to find other subdomains or files that might reveal sensitive information.

I was fuzzing using **subfinder**, **assetfinder**, and **katana**, but I couldn't find anything interesting. I also tried to find things manually and found `api/docs`, which is the API documentation.

As shown in the pic below, the API documentation provided different endpoints and information about what a JWT payload contains. I had also found this information in:

```text
/backup/superset_config_2023.bak
```

![Screenshot 3](attachments/screenshot-03.png)



## 4. JWT Information and Token Forging

After getting information about the JWT type and payload, I decided to forge the tokens, which could help me bypass the login authentication.

The payload used was:

```json
{
    "tid": "9a8b7c6d-5e4f-3a2b-1c0d-e9f8a7b6c5d4",
    "aud": "https://analytics.kronos.internal/api",
    "appid": "c3f2e1d0-b9a8-7654-3210-fedcba987654",
    "upn": "admin"
}
```

> **Note:** RBAC (Role-Based Access Control) is a security mechanism that assigns permissions to users based on their roles.

Now, let's forge the JWT for admin RBAC using [token.dev](https://www.token.dev/).

Here is the forged JWT.

![Screenshot 4](attachments/screenshot-04.png)

## 5. Querying the Database Tables

Now let's use **Burp Suite** to list all tables available for `CoreAnalytics`, which is specified as the active route in the backup files.

We also use the URL specified in the API reference:

```http
GET /v1/GetTables?routingTarget={target}
```

> **Note:** Whenever we try to use a forged key for authentication, we should add the `Authorization` header to use it.

Now we have got a list of database tables. There is also an interesting table which can reveal the flag, and it is called `flag_vault`.

## 6. Retrieving the Flag

Then, using `POST /v2/Query`, we can retrieve the flag.

The request should contain the following query body, which helps us select everything in the table called `flag_value`. Its `Content-Type` is `application/json`.

```http
POST /v2/Query
Content-Type: application/json
```

```json
{
    "routingTarget": "CoreAnalytics",
    "query": "SELECT * FROM flag_value;"
}
```

![Screenshot 5](attachments/screenshot-05.png)



## 7. Result

**BOOM! We got the flag.**

```text
AdwaCTF{titan-s-fall_2b9dd0a14aeb8d44}
```
![Screenshot 6](attachments/screenshot-06.png)
