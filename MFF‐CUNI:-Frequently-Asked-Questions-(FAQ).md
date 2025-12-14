This page contains frequently asked questions collected at MFF UK. You can find the general FAQ [here](https://github.com/ReCodEx/wiki/wiki/FAQ).
For clarity, the questions are divided into several categories.

If you cannot find the answer here, please check the [user documentation](https://github.com/ReCodEx/wiki/wiki/User-documentation).

## All users

> **How do I create an account?**

Accounts for students and employees of MFF (and selected other faculties) are created automatically on your first login via CAS (*Sign in by external authenticator*).

> **CAS authentication succeeds, but my account is not created. What should I do?**

The problem is most likely in your attributes in the CUNI LDAP directory. Accounts are created only for regular students and teachers. If you are a different type of student (Erasmus intern, lifelong learning, ...) or a different type of employee, proceed as follows:
1. If you are a regular student at MFF, verify that this is also true in your records (e.g., that your studies are not interrupted). If the issue is there, try to resolve it via the study office.
2. Contact the teacher of the course you want to take and provide your contact details (use the same e‑mail address as in SIS). The teacher will send you an invitation, based on which you can create a local account.
3. If the previous rule cannot be applied, contact support (`recodex@mff.cuni.cz`).

After creating a local account, you can also log in via CAS (the accounts will be paired automatically). The local account must use the same e‑mail address as your CAS account.

> **Can I also get a local account?**

Yes, and it is a good idea. You can then log in even if CAS is down. After signing in (via CAS), look for the *Create local account* button on the *Settings* page.

> **What if I forget the password for my local account?**

Click the link below the sign-in form (*Reset your password*). After entering your e‑mail address, you will be sent a one-time link to change your password.

> **ReCodEx says my account is disabled when I try to sign in!**

We remove accounts in ReCodEx after several years of inactivity. The first step before removal is disabling the account. If you have not signed in for years, this is the most likely reason. Contact support (`recodex@mff.cuni.cz`) and ask to have your account enabled.


## Students

First of all, we would like to ask you to discuss any issues you cannot solve yourself (even after reading this text) with your teacher first. Contact support only if the teacher cannot resolve the issue, or if you have no other option. Thank you :)

> **Why don’t I see any groups after my first login?**

Unless your course says otherwise, group enrollment is handled by the *SIS integration* module. There you will see the list of your SIS scheduling events and the corresponding ReCodEx groups, which you can then join.

> **Why don’t I see any/appropriate groups at my scheduling events in SIS integration?**

Groups are created by the teacher for their course — please contact them. It is possible they have not created the groups yet, or they use a different mechanism to add students to a group (e.g., they sent you an invitation).

> **Can I leave a group?**

It depends on the group configuration. If you do not see a button to leave the group, the teacher has not enabled this for students in that group. If you have a legitimate reason (e.g., you are changing seminars), ask your teacher to remove you from the group.

> **Why do we only have X (usually 50) submission attempts? That’s not enough to debug the assignment...**

ReCodEx is a tool for submitting (debugged) solutions, not for online debugging. The number of submissions is limited to prevent overloading the system. It is also meant to motivate you to test (or at least compile) your solution before submitting it. If you run out of attempts, the teacher can delete old (incorrect) submissions, which effectively gives you more attempts.

> **I submitted my solution, but instead of results, I see that the solution _failed_. What am I doing wrong?**

Evaluation can fail for several reasons; the most common are:
- You are submitting files you are not supposed to. The report will contain a message like `File xxx is already defined by the author of the exercise`, indicating a file that you should not have submitted. Read the assignment specification again.
- The assignment is misconfigured. Do not submit again; contact your teacher.
- A ReCodEx backend issue. The system is continuously monitored, so it is also possible that a fix is already in progress. In any case, **do not submit again**; contact your teacher, or wait for the fix.

If the issue is in the assignment or the system itself, the already submitted solution will be re-evaluated after the fix, so there is no need to submit again.


## Teachers

> **How does group organization work in ReCodEx?**

Most courses use a three-level hierarchy: Course group > Semester > Tutorial group (corresponding to a timetable sheet). Tutorial groups are regular groups (students join them and assignments are created there); the other levels are organizational (students cannot join them). Course groups (the top level) typically also serve as a folder for assignments (from which *assigned exercises* are created in tutorial groups). After the semester (or academic year) ends, the semester group (together with its whole subtree) is moved to the archive.

> **The semester has started, but I still have no tutorial groups. Why?**

You create tutorial groups in the *SIS integration* module, where you will see the list of courses (timetable sheets) you teach. You can either create a new group under the appropriate semester and course subtree, or link a timetable sheet to an existing group that you administer. If you still do not have the corresponding groups for the course/semester, contact support (`recodex@mff.cuni.cz`).

> **Why don’t I see any students in a newly created group?**

SIS does not allow us to automatically load enrolled students. Students can join the created groups themselves via the *SIS integration* module (where they see the groups corresponding to their timetable sheets).

> **Can I add students in another way?**

You can add students manually one by one (*Students in group*, the *Add student* form). In the same place, you can also *Invite to registration* a student who does not yet have an account in SIS (if they have a CAS/LDAP account, it is necessary to fill in the same e‑mail address so that the accounts can be paired later). Alternatively, you can create an *Invitation* (link), which can be sent to students via other channels (e‑mail, Mattermost, ...).

> **What is the difference between an administrator and a group leader?**

An administrator has all permissions for the group and its subgroups. A leader cannot manage teachers in the group and this permission is not inherited by subgroups; otherwise they have the same permissions as an administrator (they can manage students, create assignments, ...). Leaders are also not shown in the list of administrators (in the tree views of groups).

> **Who is a group observer?**

This is a user role in a group (like administrator or teacher). An observer can see all information in the group, but only in read-only mode.

> **A student disappeared from my group. Where did they go?**

By default, students can leave a group themselves (without the teacher’s knowledge). If this is undesirable, adjust the group settings and enable *Retain students*. In such a group, only a teacher (administrator/leader) can remove students. You can also easily add the student back to the group (and you will see their submitted solutions and points again; this data is not deleted when they leave the group).

> **What is an exam group?**

This is just a flag indicating that the group is used for a one-time test/exam (an icon will be shown for the group). This flag is independent of the [exam date settings](https://github.com/ReCodEx/wiki/wiki/User-documentation%3A-Exam-groups), which can also be planned in a normal group.

> **I accidentally deleted a group/exercise. Can it be recovered?**

There is no need to panic. Key entities (groups, exercises, assigned exercises, ...) are never physically deleted; they are only marked as deleted in the database. The operation can therefore be reverted, but it requires an intervention by a system administrator. If this happens, contact support (`recodex@mff.cuni.cz`) as soon as possible and provide as much information as you can (what and where you deleted, roughly when it happened, ...).

> **I often need to perform bulk operations in ReCodEx. How do I avoid endless clicking?**

ReCodEx has a standard REST API that is [documented here](https://recodex.github.io/api/). In addition, we provide a [Python library](https://github.com/ReCodEx/pylib) and its command-line extension [CLI](https://github.com/ReCodEx/cli). With their help, you can automate many operations using scripts in Python or Bash. For debugging, it is a good idea to try scripts on our [ReCodEx test instance](https://recodex-test.ms.mff.cuni.cz/), where production data is copied every night.

