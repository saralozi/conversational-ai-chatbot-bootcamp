# Lecture 3: LLM-Based Chatbot Development (part 1): NLP basics, Docker & self-hosting n8n

_My study notes from the bootcamp._

How a chatbot understands a user: NLP basics, intents, entities, user intent modeling, conversation flow design, fallback handling

n8n from the online cloud version -\> local

Run in Docker, give a public link with Cloudflare, connect Google accounts through OAuth app and build a workflow that sends important emails to Telegram with a draft reply.

-\> Docker basics

Pack a program together with everything it needs (version, libraries, packages) so it runs the same on Windows, Mac, Linux, or a server

**Image**: A packed, read-only copy of a program & everything it needs

**Container**: A running copy of an image. You can run many containers from 1 image with different settings. The program that is actually running.

**Volume**: storage that lives outside the container, so data survives when the container is stopped / deleted / crashes

**Port**: The number a service listens to

Anything saved inside a container is lost when it is deleted.

Real data goes in a volume.

To update a program, you pull a new image, stop the old container, and start a new one with the same settings & volume. Your data stays.

-\> Why container instead of virtual machines

Virtual machines: start a whole OS, then the program. Restart time is about 5-10 minutes. Heavy resource use. If it crashes, it can use up all resources & freeze

Container: start only your program. Restart time is within seconds. Resource use is light. If it crashes, a new container can start before the old one even dies

-\> Daily Docker commands

docker ps -\> list running containers

docker logs \<name\> -\> show a container’s logs

docker stop \<name\> -\>

docker start \<name\>

docker kill \<name\> stop the container instantly

Docker Desktop is the app with a visual interface

Deleting and re-creating the container is safe.

-\> Running n8n locally in Docker

1.  Install Docker Desktop

2.  Pull the image (n8nio/n8n)

3.  Create a volume

> Volumes tab / Create / Name it in n8n_data
>
> n8n keeps the database, settings, and credentials

4.  Run a container

> Images tab / n8nio/n8n
>
> Container name, host port, volume

5.  Open n8n

6.  Get the free license key

-\> Environmental variables

GENERIC_TIMEZONE

N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS -\> true (avoids file permission errors)

WEBHOOK_URL -\> public https link from Cloudflare tunnel

-\> Why self-host n8n and where

n8n cloud plans charge by workflow executions (each time a trigger starts a workflow, no matter how many nodes it has)

Self-hosted community has no such limit.

-\> Choosing a server (VPS)

VPS: Virtual Private Server

A rented virtual computer in a data center.

Can rent from Hostinger, Google Cloud AWS, or keep everything in your own computer for free.

CPU: take 2 not 1

RAM: 4-8 GB

Disk: around 100GB

Prefer a plain Linux VPS over n8n hosting packages

-\> Docker Hub

Docker Hub works like a marketplace.

Search for a tool & run it locally instead of paying for a hosted version

Examples

Supabase: all-in-one backend (Postgres, login/auth, storage, vector search, logs)

Similar to Firebase

PotgreSQL: SQL database, many related tables like Excel sheets grouped into schemas

pgvector: PotgreSQL extension that stores vectors used for RAG

-\> Making local n8n public with a Cloudflaret tunnel

localhost exists only on your computer

Google, Telegram cannot send anything to it.

Cloudflare quick tunnel -\> gives local n8n a random public HTTPS link, with no account & sign up

1.  Open terminal

2.  Install the tool

3.  Start the tunnel

4.  Copy link

5.  Recreate the n8n container with the WEBHOOK_URL set to that link

The quicktunnel link changes everytime you restart your computer or the tunnel

For a permanent link you need your own domain.

-\> Google Cloud Console: OAuth credentials

Google Cloud Console

Create new project

Enable the API you need

Google Sheets API / Google Drive API / Gmail API

Credentials / Create / OAuth Client ID / Web Application

Authorized redirect URIs: in n8n, open Google credentials and copy its OAuth Redirect URL

Paste it and also add the public tunnel link

Client ID & Client Secret in n8n credential

Sign in with Google

1 OAuth client can be used for Sheets, Drive, Gmail

Just enable each API

\- \> How to prompt AI to build or fix a workflow

1.  Set the scene

> “I have a workflow…” + sc and JSON

2.  State the goal

3.  Give the frame

> The exact steps. A clear frame keeps answers short and on target

4.  Say what you want back

5.  Invite questions

> “Ask me if anything goes wrong."

Docker -\> A platform that runs programs in containers, the same way on any computer

Environmental Variable -\> A setting passed to a container when it starts

Webhook -\> A URL another service calls to send data or start a workflow

Polling -\> Checking for new data on a schedule

MCP -\> a standard way to give AI agents tools

---
[← All notes](README.md)
