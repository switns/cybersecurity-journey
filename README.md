# cybersecurity-journey
# Lesson 1: Linux basics and permissions

## Goal

(learn to navigate linux,create filkes and control permisson)

## Commands I used

- echo "text" > file : ”this is my first cyb practice file” > secret.txt
- chmod 600 file : secret.txt
- ls -l : -rw—— nskali nskali 34 dec 09:45 secret.txt
- nano file : hello.sh
- chmod 755 file : hello.sh
- ./hello.sh : running as nskali

## Error I hit

What I saw: permission denied ./hello.sh
<img width="352" height="506" alt="Screenshot 2026-12-25 at 10 10 22 AM" src="https://github.com/user-attachments/assets/707c47a9-86de-4d9a-8c42-7f1f9110d5f6" />
Why it happened: because i don’t have the enough permisson.
How I fixed it: chmod 755 hello.sh

## What I learned

- Permissions: chmod 755
- Why not to work as root: wrong command can damage the entire system.



# Lesson 2: IP addresses and ports

## Goal: opening a port on a web server 


## Key ideas
- IP address: identifies the machine on a network
- Port: identify the services
- Listening: open port

## Commands I used
- `python3 -m http.server 8000 --bind 127.0.0.1` : 127.0.0.1 - - 01/jan/2027 08:35:00 "GET / HTTP/1.1" 200 -
- `ss -tln` : LISTEN 0 5 127.0.0.1:8000
- `curl http://127.0.0.1:8000` : my first server

## Results
- 200 means: request succeeded
- 404 means: server answered but file doesn't exist
- "Failed to connect" means: no connection was made because nothing was listening

<img width="582" height="359" alt="Screenshot 2027-01-01 at 9 08 01 AM" src="https://github.com/user-attachments/assets/c2670af6-641a-42b2-a8b3-a6844a91e688" />
<img width="472" height="551" alt="Screenshot 2027-01-01 at 9 08 18 AM" src="https://github.com/user-attachments/assets/6b2d390f-5180-4d2b-aeb9-7f63e7d042fb" />


