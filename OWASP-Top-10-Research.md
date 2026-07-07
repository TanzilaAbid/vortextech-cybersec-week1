# OWASP Top 10 Vulnerabilities — Research Document

**Track:** Cyber Security Internship — VortexTech
**Week:** 1 of 4
**Reference:** OWASP Top 10:2025 (latest official release, owasp.org)

---

## Introduction

The OWASP Top 10 is a document published by the Open Web Application Security Project that lists the most critical security risks facing web applications today. It's updated every few years based on real breach data and input from security professionals worldwide. Below are five vulnerabilities from the current (2025) list, explained in plain language, along with how they get exploited, a real-world example, and how developers can prevent them.

---

## 1. Broken Access Control

**What it is:**
Access control is basically the rulebook that decides who is allowed to see or do what in an application. "Broken" access control means those rules aren't enforced properly — so a regular user might be able to view someone else's data, or even perform admin-level actions they were never supposed to have access to. Think of it like a hotel where your keycard is supposed to only open your room, but due to a mistake, it actually opens every room in the building.

**How an attacker exploits it:**
A very common trick is changing a number in a URL or API request. For example, if a website shows your invoice at `example.com/invoice?id=1023`, an attacker might simply change the number to `id=1024` and see someone else's invoice — because the server never checked whether that invoice actually belonged to the person asking for it. This specific pattern is called an "Insecure Direct Object Reference" (IDOR).

**Real-world example:**
In 2019, First American Financial Corporation exposed around 885 million sensitive mortgage documents (including bank account numbers and social security numbers). Anyone who had a link to one document could simply change the number in the URL and browse through millions of other people's private records — no login or hacking skill required.

**How to prevent it:**
Always check permissions on the *server side* for every single request — never assume a user can only reach data they're "supposed to." A good practice is to verify "does this logged-in user actually own this record?" before returning any data, rather than trusting IDs sent from the browser.

---

## 2. Injection (e.g., SQL Injection)

**What it is:**
Injection happens when an application takes input from a user (like a search box or login form) and passes it directly into a command or database query without checking it properly. This lets an attacker "inject" their own instructions into that command, tricking the system into doing something it was never meant to do.

**How an attacker exploits it:**
Imagine a login form that builds a database query like this behind the scenes:
`SELECT * FROM users WHERE username = 'INPUT' AND password = 'INPUT'`
If the attacker types `' OR '1'='1` into the username field instead of a real username, the query becomes something that's always true, and the system logs them in without ever knowing a real password. This is one of the simplest and oldest forms of SQL Injection.

**Real-world example:**
In 2011, Sony Pictures suffered a major breach where attackers used SQL injection to steal over one million user passwords, email addresses, and personal details, which were reportedly stored in plain text — making the damage even worse.

**How to prevent it:**
Use **parameterized queries (prepared statements)** instead of building queries by directly gluing together user input and SQL code. This way, user input is always treated as plain data, never as executable command logic, no matter what the attacker types in.

---

## 3. Cryptographic Failures

**What it is:**
This category covers situations where sensitive data (passwords, credit card numbers, personal details) isn't properly protected using encryption — either because it's not encrypted at all, or because a weak/outdated method was used. It used to be called "Sensitive Data Exposure" before OWASP renamed it to point at the actual root cause.

**How an attacker exploits it:**
If a company stores passwords in plain text, or encrypts them using a weak, reversible method, an attacker who manages to steal the database doesn't need to "crack" anything — they can just read the passwords directly, or reverse the weak encryption in bulk using automated tools.

**Real-world example:**
In 2013, Adobe suffered a breach affecting around 150 million user accounts. Instead of properly hashing passwords, Adobe had encrypted them with an outdated, reversible method — and even stored password hints in plain text next to them, which made it far easier for attackers to figure out the real passwords.

**How to prevent it:**
Never store passwords in plain text or with reversible encryption — use a strong, modern **one-way hashing algorithm** (like bcrypt or Argon2) that is specifically designed for passwords, along with salting, so even identical passwords produce different stored values.

---

## 4. Security Misconfiguration

**What it is:**
This happens when an application, server, or cloud service is set up carelessly — like leaving default passwords unchanged, leaving debug features turned on in production, or leaving a storage bucket open to the public internet. It's less about a coding bug and more about careless setup or configuration.

**How an attacker exploits it:**
Attackers routinely scan the internet for cloud storage buckets or servers that were accidentally left "public" instead of "private." Once found, if there's no proper authentication required, they can simply download whatever is sitting inside — no clever hacking needed, just checking a door that was left unlocked.

**Real-world example:**
In 2019, Capital One suffered a breach exposing data from about 100 million customers. The root cause was a misconfigured firewall on their cloud (AWS) infrastructure, which allowed an attacker to reach internal systems and pull out large amounts of customer data, including social security and bank account numbers.

**How to prevent it:**
Follow a "secure by default" setup process — disable unused features, change all default credentials immediately, and regularly audit cloud storage and firewall settings to make sure nothing is exposed to the public that shouldn't be. Automated configuration-scanning tools can catch many of these mistakes before attackers do.

---

## 5. Software Supply Chain Failures

**What it is:**
Modern applications are built using tons of third-party code — open-source libraries, frameworks, and software updates from other companies. A "supply chain failure" happens when one of those trusted external components is compromised, and the malicious code rides along into every application that uses it.

**How an attacker exploits it:**
Instead of attacking a company directly (which might have strong defenses), an attacker targets a smaller software vendor that many companies trust and depend on. If the attacker manages to slip malicious code into that vendor's official update, it gets automatically installed by thousands of customers who trust that update as "safe."

**Real-world example:**
In 2020, attackers compromised SolarWinds, a company whose network-monitoring software (Orion) was used by thousands of organizations, including U.S. government agencies. The attackers inserted malicious code into a legitimate software update, which was then unknowingly installed by around 18,000 organizations, giving attackers a hidden backdoor into many of their networks.

**How to prevent it:**
Maintain a **Software Bill of Materials (SBOM)** — an inventory of every third-party library and dependency your application uses — and regularly scan them for known vulnerabilities. Also verify the authenticity of updates (e.g., through digital signatures) before deploying them, rather than automatically trusting every update as safe.

---

## Personal Reflection

Out of all five, **Software Supply Chain Failures** surprised me the most. Before this research, I always pictured hackers attacking a company's own website or servers directly. It's unsettling to realize that even a company with excellent internal security can be compromised simply because they trusted a third-party update — something most developers don't even think to question. It really changed how I think about "trust" in software: just because code comes from an official, well-known source doesn't automatically mean it's safe.

---

*Prepared as part of the VortexTech Cyber Security Internship — Week 1 Task.*
