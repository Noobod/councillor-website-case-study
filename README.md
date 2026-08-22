# Community Voice — WordPress Plugin

Community Voice is a custom WordPress plugin built to improve how community requests are submitted, tracked, and managed for a local councillor's public website. It replaces basic email-based contact forms with a structured, trackable system inside WordPress.

> **Note:** This repository contains no source code. The plugin was built during my internship at SoftLabs Pty Ltd (November 2025 – January 2026) and the code is their property. This is a written case study of the work.

---

## Live Website

**Live Site:** https://sreenipillamarri.com.au/

---

## Problem

Before Community Voice, community requests were handled through:

- Simple contact forms sent directly to email
- No request tracking or status visibility
- Manual follow-ups via inbox
- No structured data storage

This resulted in missed follow-ups, poor record keeping, and increased admin effort.

---

## Solution

Community Voice introduces a custom WordPress plugin that centralises community requests into a manageable internal system with admin workflows and structured storage.

---

## Features

### Public Users

- Community request submission form
- Option to submit anonymously or with contact details
- File upload support for attachments
- AI-powered chatbot integrated into the website to assist visitors and handle pre-qualifying questions

### Admin (WordPress Dashboard)

- View and manage all submissions in one place
- Track request status (pending, in progress, resolved)
- Reference IDs for easier follow-ups
- Email notifications for new submissions

---

## Tech Stack

- **Language:** PHP
- **CMS:** WordPress
- **Database:** MySQL (custom tables)
- **Architecture:** WordPress Plugin APIs and hooks

---

## Architecture & Design

- Built as a standalone WordPress plugin
- Uses custom database tables rather than default post types
- Server-side validation and security checks
- Designed for non-technical admin users

The plugin follows WordPress coding standards for compatibility and maintainability.

---

## Plugin Capabilities

- Activation and deactivation hooks
- Database table creation and cleanup
- Secure form handling
- Admin dashboard integration

---

## Outcome

- Community requests centralised inside WordPress rather than scattered across an inbox
- Request status visible to both the office and the submitter
- Reduced reliance on email for tracking
- More consistent follow-ups

---

## How the Work Was Done

I proposed features to the development team, who were based in India, over Microsoft Teams. Once a feature was approved, I built it on a test site; if the team was satisfied with it there, it was promoted to the live website.

I was the only person working in WordPress and PHP — the rest of the team worked in .NET and C# on a separate product.

---

## What I Learned

- WordPress plugin architecture — hooks, activation lifecycle, and admin integration
- Backend development in PHP
- Custom database schema design
- Building admin tools for non-technical users
- Translating real business requirements into working features

I had prior WordPress experience from earlier work, but that was theme customisation and site-building. Writing a plugin from scratch — backend logic, plugin APIs, custom data storage — was new.

---

## Links

- **Live Website:** https://sreenipillamarri.com.au/
- **Portfolio:** https://kapilyadav.dev
- **LinkedIn:** https://linkedin.com/in/yadav-kapil
