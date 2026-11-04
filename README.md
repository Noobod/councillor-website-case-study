# Community Voice: WordPress Plugin

A custom WordPress plugin I built during my internship at SoftLabs (November 2025 – January 2026) for a local councillor's website.

> **Note:** This repo has no source code. The code belongs to SoftLabs, so this is a write-up of the work only.

## The problem
People sent their concerns through a basic contact form that went straight to email. There was no reference number, no way to track a request, and things were easy to miss.

## What I built
A plugin that turned those emails into a proper request system inside WordPress.

**For the public**
- Submit a request, with or without your name
- Attach files
- Get a reference ID to follow it up

**For the office (WordPress dashboard)**
- See every request in one place
- Update each request's status
- Email notifications to the admin and the person who submitted

## Security
- WordPress nonces on the form
- Server-side checks and sanitisation on every input
- Blocked direct access to plugin files
- Request data kept out of public view

## A problem I worked around
The site had no Elementor Pro licence, so custom page templates and a header.php approach didn't work. I built everything through functions.php and WordPress hooks instead, loading scripts only where they were needed.

## How the work was done
I was the only one working in WordPress and PHP. The rest of the team worked in .NET and C#, based in India. I proposed features over Microsoft Teams, they reviewed and approved them, and I built and tested everything on a staging site before it went live.

I also built and tested an AI chatbot on the staging site to answer visitors' first questions. It wasn't moved to the live site before my internship ended.

## What I learned
I already knew WordPress from building sites at my first job, but that was themes and page building. Writing a plugin was new: plugin hooks, activation and deactivation, storing data properly, and building admin screens for people who aren't technical.

## Tech
PHP · WordPress Plugin APIs and hooks · MySQL

## Links
- Portfolio: https://kapilyadav.dev
- LinkedIn: https://linkedin.com/in/yadav-kapil
