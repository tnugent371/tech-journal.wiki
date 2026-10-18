Trevor Nugent
SEC - 335
Initial Access and Execution


# Phase Zero

<img width="932" height="540" alt="Screenshot 2026-10-18 at 9 08 34 AM" src="https://github.com/user-attachments/assets/131239b0-512a-4632-b4f5-31e1f36f413a" />
Screenshot shows initial whoami, id, sudo -l, and winpeas run.
<img width="989" height="638" alt="Screenshot 2026-10-18 at 11 09 08 AM" src="https://github.com/user-attachments/assets/b0552378-cc7f-4c9b-a778-11825b38d5a2" />
Screenshot shows manual enumeration commands.


Vector | Thing
-- | --
V1 | /opt/lab/bin writable
V2 | find as sudo
V3 | /opt/lab/scripts/rotate.sh writable
V4 | /opt/lab/bin/agent missing
V5 | /opt/lab/bin writable
V6 | /etc/update-motd.d/ writable
V7 | /opt/lab/bin/python3 runs with owner perms

# Phase One

<img width="749" height="448" alt="Screenshot 2026-10-18 at 11 19 29 AM" src="https://github.com/user-attachments/assets/a78ef62f-b8c4-4417-a6e2-37eacad7749a" />
Screenshot shows results from ls, ss, hostname, rootshell, and id

# Phase Two

<img width="550" height="151" alt="Screenshot 2026-10-18 at 11 23 03 AM" src="https://github.com/user-attachments/assets/1d5682e3-f551-4f7a-a242-8dda2d74a740" />
Screenshot shows elevation with find, then a hostname and id to prove said elevation to root.

# Phase Three

<img width="669" height="160" alt="Screenshot 2026-10-18 at 11 24 55 AM" src="https://github.com/user-attachments/assets/7f126cb6-fb45-4bf8-939f-92a822f97baa" />
Screenshot shows elevation with a cron job, then an id to prove said elevation.

# Phase Four

<img width="670" height="160" alt="Screenshot 2026-10-18 at 11 27 11 AM" src="https://github.com/user-attachments/assets/b026a087-781b-4b5e-ab01-98497498513f" />
Screenshot shows elevation with a cron job, then an id to prove said elevation.

# Phase Five

<img width="656" height="197" alt="Screenshot 2026-10-18 at 11 29 51 AM" src="https://github.com/user-attachments/assets/71968295-c922-41c5-8ac8-83357e37b10e" />
Screenshot shows elevation with ls, then an id to prove said elevation.

# Phase Six

<img width="693" height="899" alt="Screenshot 2026-10-18 at 11 33 46 AM" src="https://github.com/user-attachments/assets/f0544e8d-4b91-4940-beca-dcfd75f1f653" />
Screenshot showing script in MOD, relog, and then elevation with an id.  Not sure why ls is still returning an error but I was still able to elevate so I think it's fine?

# Phase Seven

<img width="734" height="76" alt="Screenshot 2026-10-18 at 11 36 05 AM" src="https://github.com/user-attachments/assets/e6f18e14-0725-46b7-8d8d-3504efc4cc8a" />
Screenshot shows elevation with python, then an id to prove said elevation.