# TryHackMe Room: Defensive Security Intro

**Room URL:** [https://tryhackme.com/room/defensivesecurityintro](https://tryhackme.com/room/defensivesecurityintro)

![Defensive Security Intro room banner](images/01-room-banner.png)

Get a taster for how cyber defenders stop a hacker in this interactive scenario.

---

## Task 1: You're the First Line of Defence

### What does a defender actually do?

Imagine, right now, somewhere, hackers are quietly testing a company's website. Secretly exploring ways to hack into their computers.

These hackers are sneaky and full of tricks. The people whose job it is to notice these hackers, protect the company and stop the hackers are called **defenders**.

You will get to experience being a defender in this room. No experience needed. Just curiosity.

**Q1. What does a defender do when a hack is detected?**

- a. Investigate and stop the hackers
- b. Start hacking back

**Answer:** `Investigate and stop the hackers`

![Task 1 answer](images/02-task1-answer.png)

---

## Task 2: Something Looks Wrong...

Let's get right into the action and have you experience a real security dashboard, like a defender would use. Click the green **View Site** to launch the dashboard.

These security dashboards contain all sorts of information. Defenders call these **alerts**, and they tell the defender what is happening on the company computers. The skill of a good defender is being able to recognise the important alert out of the noisy ones.

You'll need to:

- Look at the security dashboard.
- Review the recent alerts on the dashboard.
- Find the alert that looks the most suspicious. A hacker has triggered one.

**Q1. What IP address is the attack coming from?**

**Answer:** `32.122.195.63`

![Security dashboard showing the critical alert](images/03-security-dashboard-alert.png)

![Task 2 answer](images/04-task2-answer.png)

---

## Task 3: What are Hackers Looking for?

Here's where it gets even more interesting. In cyber security, it's important to have an open mindset. Thinking about how a hacker works can help us in our defence.

Hackers can be aggressive, sneaky, or both. From quickly trying many ways to break into an organisation to confuse the defenders, to being careful, quiet, and waiting for the right time to strike.

Let's see what the hackers are trying to do by clicking **Investigate** in the Security Dashboard.

**Q1. What is the latest URL the hacker found?**

![Pages the attacker tried to open](images/05-investigate-pages-tried.png)

**Answer:** `https://fakebank.thm/admin`

![Task 3 answer](images/06-task3-answer.png)

---

## Task 4: Stop the Hack

Now comes the satisfying part. We now know who the hacker is and what they are trying to do. Defenders can use a range of techniques and tools to take steps to stop the hacker in their tracks. This is what you'll be doing now.

To stop the hacker, we will be blocking their access, slowing down how quickly the important pages can be accessed, and turning on protection so that another hack like this cannot happen again.

**Q1. Copy the flag that appears when the hacker has been stopped.**

![Respond panel](images/07-respond-panel.png)

### Step 1: Block the attacker IP address

Block `32.122.195.63` (found in Task 2).

![Step 1: block the attacker IP](images/08-step1-block-ip.png)

### Step 2: Slow the request limit from the attacker IP

![Step 2: slow their requests](images/09-step2-slow-requests.png)

### Step 3: Turn the protection on

This filters out this kind of probing.

![Step 3: turn on protection](images/10-step3-turn-on-protection.png)

**Answer:** `THM{threat_stopped}`

![Threat neutralised](images/11-threat-neutralised.png)

![Task 4 answer](images/12-task4-answer.png)

---

## Summary

| Task | Topic | Answer |
|------|-------|--------|
| 1 | You're the First Line of Defence | Investigate and stop the hackers |
| 2 | Something Looks Wrong | 32.122.195.63 |
| 3 | What are Hackers Looking for? | https://fakebank.thm/admin |
| 4 | Stop the Hack | THM{threat_stopped} |
