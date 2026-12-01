# TryHackMe Room: Offensive Security Intro

**Room URL:** [https://tryhackme.com/room/offensivesecurityintro](https://tryhackme.com/room/offensivesecurityintro)

Hack your first website (legally, in a safe environment) and experience an ethical hacker's job.

---

## Task 1: Think like a Hacker!

**Offensive Security** is all about thinking like an attacker to find weaknesses before real hackers do.

In this room, you'll hack your first website in a safe and legal environment to see how ethical hackers operate.

**Q1. Which term describes simulating a hacker's actions to find weaknesses?**

- a. Offensive Security
- b. Defensive Security

**Answer:** `Offensive Security`

---

## Task 2: Starting the Lab

This room uses a virtual desktop to simulate a real system. A browser will automatically open, displaying **FakeBank**, a fake banking application. This is what you will be targeting.

**Q1. What is the bank account number in the FakeBank application?**

**Answer:** `8881`

---

## Task 3: Find Hidden Pages

### Goal

Find a weakness in the FakeBank application. One common mistake is leaving hidden pages accessible.

### Open the Terminal

Open the Terminal on the machine. You will use it to run your first hacking tool, **dirbuster**.

### Finding Hidden Pages

To find hidden pages, we will use `dirb` with the URL we wish to search:

```bash
dirb http://fakebank.thm
```

Any lines in the output that start with `+` are pages that have been found. Dirb will find two URLs.

**Q1. Dirb found one URL, `http://fakebank.thm/images`. What is the other hidden URL?**

**Answer:** `http://fakebank.thm/bank-transfer`

---

## Task 4: Attack the Admin Page

You should now have found a hidden admin panel that lets you add money to your account.

To open this URL in the browser of the simulated desktop, add `/bank-transfer` to the URL in the browser.

Use your account number `8881` and deposit **$2000** (or more). After depositing, return to your account page and confirm the balance is now positive.

**Q1. When your balance turns positive, a pop-up with green text appears. Enter the green words as the answer.**

**Answer:** `BANK-HACKED`

---

## Summary

| Task | Topic | Answer |
|------|-------|--------|
| 1 | Think like a Hacker | Offensive Security |
| 2 | Starting the Lab | 8881 |
| 3 | Find Hidden Pages | http://fakebank.thm/bank-transfer |
| 4 | Attack the Admin Page | BANK-HACKED |
