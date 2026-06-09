# Hack The Box - Easy - Headless

## Which is the highest open TCP port on the target machine?

- Answer: 5000

## What is the title of the page that comes up if the site detects an attack in the contact support form?

- Answer: Hacking Attempt Detected

Method: POST
URL: http://10.129.18.87:5000/support
Headers: Host: 10.129.18.87:5000
User-Agent: Mozilla/5.0 (X11; Linux x86*64; rv:140.0) Gecko/20100101 Firefox/140.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/\_;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Content-Type: application/x-www-form-urlencoded
Content-Length: 134
Origin: http://10.129.18.87:5000
Connection: keep-alive
Referer: http://10.129.18.87:5000/support
Cookie: is_admin=InVzZXIi.uAlmXlTvm8vyihjNaPDWnvB_Zfs
Upgrade-Insecure-Requests: 1
Priority: u=0, i

## What is the name of the cookie that is set for a logged in user on the site?

- Answer: is_admin

## What is the relative url of the page on Headless that requires authorization to access?

- Answer: /dashboard

## What is the parameter name on POST requests to /dashboard that has a vulnerability in it?

- Answer: date

## What is the name of the user that the web application is running as?

- Repository: https://github.com/Paradoxis/Flask-Unsign

- Command: flask-unsign --unsign --cookie "InVzZXIi.uAlmXlTvm8vyihjNaPDWnvB_Zfs" --wordlist /usr/share/wordlists/rockyou.txt --no-literal-eval

- Reference Link: https://community.f5.com/kb/technicalarticles/cross-site-scripting-xss-exploit-paths/275166

- Admin Cookie: ImFkbWluIg.dmzDkZNEm6CK0oyL1fbM-SnXpH0

- Answer: dvir

## Submit the flag located in the dvir user's home directory.

- Answer: 1a0c88ccc3db50a2dfc5b0877486a415

## What is the full path to the script that dvir can run as any user without a password?

- Answer: initdb.sh

## Root Flag

- Answer: 32843817febc0a3411f1cd24a173da31
