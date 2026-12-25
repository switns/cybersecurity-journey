# cybersecurity-journey
# Lesson 1: Linux basics and permissions

## Goal

(creating a script nskali can only read write and excute)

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

- Permissions: chmod 775 …chmod 640.. chmod 600
- Why not to work as root: wrong command can damage the entire system.
