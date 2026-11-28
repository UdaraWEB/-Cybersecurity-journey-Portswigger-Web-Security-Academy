# Lab: Username enumeration via subtly different responses

**Vulnerability:** Username Enumeration & Password Brute Force

### How to Solve
1. Captured the `POST /login` request using Burp Suite and sent it to Intruder.
2. Loaded the candidate usernames wordlist and used Intruder to enumerate valid usernames.
3. Manually checked the responses and identified the valid username by noticing a subtle difference in the error message: `Invalid username or password` (without the trailing period).
4. Used the identified username and loaded the candidate passwords wordlist into Burp Intruder.
5. Identified the correct password `654321` from the successful `302` HTTP response.
6. Logged in using the discovered credentials and accessed the My account page.

### What I Learned
- Username enumeration through subtle error message differences.
- Using Burp Suite Intruder with custom wordlists.
- Manually analyzing HTTP responses when automated extraction is unavailable.
- Password brute-force techniques and identifying successful login attempts using HTTP status codes.
