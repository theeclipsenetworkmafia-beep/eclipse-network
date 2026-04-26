🕶 Eclipse Network

A private application system for selecting members of The Eclipse Network.

This is not an open platform.
Every applicant is reviewed manually.

🚀 Project Purpose

Eclipse Network is a controlled entry system designed to:

collect structured applications
filter participants
manage approval workflow
maintain exclusivity of the community
⚙️ Tech Stack
Next.js — frontend
Supabase — database + backend
Vercel — deployment
📋 Application Flow
User submits application form
Data is stored in database
Status is set to pending
Admin reviews submission
Decision: approved / rejected
🧠 Application Fields
Nickname
Age
Telegram contact
Experience
Motivation
Time commitment
🔐 Admin Panel

Access:

/admin

Functions:

view all applications
update status
manage selection process
🧩 Status Types
pending — waiting for review
approved — accepted into network
rejected — not selected
🌐 Deployment

Recommended deployment via:

Vercel

Environment variables required:

NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
⚠️ Philosophy

Eclipse Network is built on selectivity.
Not everyone gets in — and that is intentional.

📡 Notes

This system is designed for scalability (500–1000+ applications) and can be extended with:

authentication layer
Discord integration
notification system
role-based access control
