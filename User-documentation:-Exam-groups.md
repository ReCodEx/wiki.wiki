## TLDR Quick Start 🏃🏻‍➡️
> If you are here for the first time, please skip ahead to the *About* section.

A quick refresher/checklist for those who are already familiar with exam groups (recommended steps to follow):

**Before the exam:**
- Prepare a new group (or choose an existing group) where the exam will take place.
- Plan the exam (it is recommended to set the time slightly later than the actual planned start since the exam may be started prematurely by a click of a button).
- Assign the exam exercise, configure it (also add the exam flag), and make sure it will not be visible (at least till the exam begins).
- Add students to the group (or provide other means for the students to join the group on their own).

**The exam:**
- Starts at the scheduled time, or can be started early with a button.
- Make sure every student is locked in.
- Make the assignment visible (unless it becomes visible automatically at the beginning of the test).
- You can end the exam prematurely if all students have finished.

**After the exam:**
- The assignment is still visible and accessible to students (they can even submit solutions). It is advisable to align the assignment deadline with the end of the exam so submissions made after the exam can be easily distinguished. An alternative is to hide the assignment from the students after the exam.
- In cases of suspicious behavior during the test, the system logs can be examined. The logs record all actions (at the API level) of every user (including their IP addresses). However, logs can be accessed only by admins, so the teachers need to enlist their cooperation.

## About 💡

> Motivation: Let's make the examination in ReCodEx as secure as possible.

Maintaining a secure environment during coding tests/exams is important for the fairness of grading. Unfortunately, working with ReCodEx gives students several opportunities for cheating, which are difficult to detect even if the activity of the students is monitored closely by the teacher.

### Illicit scenarios

Security precautions implemented in ReCodEx specifically aim at scenarios where ReCodEx is used as a communication channel that enables ethically questionable behavior. Here are a few examples that are based on actual events detected by teachers:

- Student A (attending a test) shares a priori ReCodEx credentials (local login) with student B. Student B logs into the ReCodEx using the identity of A, reads the test assignment, and submits a solution instead of A. Student A merely pretends some activity in ReCodEx not to raise suspicion.
- Student A uses the comments thread or submission of text files of some assignment in the past to communicate with student B so that B can render unsanctioned help.
- Student B shares ReCodEx credentials with A, who is attending a test. Student A logs in under his own identity (to see the assignment) as well as under the identity of B (in a separate anonymous browser tab). Student A communicates the assignment (e.g., via comments thread) to B, and B solves the assignment and submits it as a solution for a different assignment in a different group (receiving 0%, which usually means it will not draw any attention). Student A downloads the solution of B to the local disk and then submits it as a solution for the test assignment.

To prevent these scenarios, we need to ensure that,
- Student A can access ReCodEx only from the PC in the lab.
- Students cannot log in to another account from the labs.

### Assumptions about infrastructure

1) Restrictions regarding which IP addresses/websites are accessible to the users are in place. If the users have access to the entire Internet, they may use various channels to communicate with their peers that could provide help, or seek the assistance of ChatGPT or similar tools.
2) The student may not use internal shared resources (like shared network drives), which may be accessed by other students (so they can be used to share information). This includes their home drives if they are stored on a network, and another user can log in outside the labs (using shared credentials) during the test.
3) Hosting PCs have unique public IP addresses that do not change during the test so that we can use IP locks (accepting requests of a user from one address only) and duly log important user actions (from which PC they have been initiated).
4) Hosting PCs have reasonably accurate and synchronized local clocks. The permissions are checked at the ReCodEx server (based on the server time), of course, but the UI changes its appearance based on the local time during an exam, and it might be confusing when an operation is enabled by the UI and subsequently prevented at the server.

## Exam terms of a group ✍️

ReCodEx provides a secure *exam mode* in the groups, which can be initiated for the duration of a test. This mode can be initiated in any group with assignments (i.e., not in an organizational group), even repeatedly; however, only one exam can be scheduled or in progress at a time.

It is usually a good idea to set up a separate group for each test so that only the test assignment and only the students attending that test term are present there; however, it can be arranged in a regular group (a group used throughout the whole semester for home assignments) as well. For the one-time exam groups, a special **Exam** flag can be set on the group Edit page (depicted below). The secure exam mode is not dependent on the **Exam** flag; the flag is merely an indicator that helps distinguish the groups apart.

![image](https://github.com/user-attachments/assets/7ccebeda-086e-4f8b-b899-ef0f105f1289)

### Setting up an exam term

A new exam term can be scheduled (or started immediately) on the *Exam Terms* page. In any case, an explicit end of the exam must be set a priori, so that students who lock themselves into the secure mode during the exam have a well-defined time when the lock ends. Please note that an exam may not take longer than **24 hours**.

![image](https://github.com/user-attachments/assets/0f7f4251-a64a-4171-b059-2a0bdba2f8a3)

When the exam is being scheduled, a *lock type* needs to be selected, which defines the level of access the locked students will have.
- **restricted**: the lock will prevent students from accessing any other group once they are locked in.
- **accepted**: the lock will permit the students to access other groups in read-only mode, but only solutions marked as **accepted** are accessible.
- **reviewed**: the lock will permit the students to access other groups in read-only mode, but only solutions marked either **accepted or reviewed** are accessible.
- **visible**: the lock will permit the students to access other groups in read-only mode, and **all** the solutions are accessible.

The *accepted* and *reviewed* lock types were introduced to allow students access to their previous solutions whilst preventing them from uploading unsanctioned source code to other groups (which may not even be accessible by the teacher who supervises the test). It is assumed that accepted or reviewed solutions were checked by a teacher, so they should be ok.

It is recommended to set the beginning time slightly later than the exam is expected to start, since it can be edited until the exam starts. For convenience, there is also a *Start Now* button, which changes the beginning to the current time.

<img width="720" height="342" alt="image" src="https://github.com/user-attachments/assets/4b7946ee-84ce-4766-8c00-72db5a43e6bc" />

Once the exam is started, only its end time may be edited. There is also a *Terminate Now* button that quickly adjusts the exam end time to the current time.

<img width="713" height="343" alt="image" src="https://github.com/user-attachments/assets/f1ee43e4-fd16-43c0-85f9-0d757fda1d32" />

Once the exam terminates, it can no longer be edited, and all the locks are released. Hence, it is usually practical to set the exam end time with a sufficient margin, especially since the teacher can cut it short with a single button.


### Locking students

When the exam begins, all students will see the following panel that informs them about the exam and allows them to lock themselves into the group. The student must initiate the locking action since the client IP needs to be recorded. Once locked, no HTTP requests from other IP addresses (for that particular user) will be allowed. Furthermore, access to other groups will be restricted based on the *lock type* (*Restricted access* type will prevent the student from visiting other groups, other lock types will allow access to other groups in read-only mode).

![image](https://github.com/user-attachments/assets/251a94d3-2fa1-4833-846c-3a21e44f7fef)

The lock will automatically expire at the end of the exam. Please note that this might slightly inconvenience the students who (physically) left the exam early and wish to attend other obligations in ReCodEx, so it is prudent to inform the students about this in advance.

### Handling exam assignments

Exam mode also affects exam assignments' visibility. An assignment can be marked as an *exam assignment* on the assignment's Edit page. This helps to manage assignment visibility (details below), but it is not mandatory (non-exam assignments will work as expected).

![image](https://github.com/user-attachments/assets/d25c283a-78ce-4884-a49f-22f784363d66)

When the group is in the exam mode (when the exam period started and has not finished yet), all exam assignments are **not** visible to students **until** they lock themselves in the group. Before (and possibly after) the exam period, the teacher must rely on usual means (assignment configuration) to hide the assignment from the students (e.g., by setting the assignment to become visible at the same time the exam period begins).

**A more secure** approach could be to simply change the visibility state of the assignment, once the teacher has verified that all the students have locked themselves in. This recommendation is based on an incident where two students collaborated, sitting at adjacent workstations (one student was able to show the assignment to another student who was not yet locked in).

**Automatic deadline and appearance time adjustments:** If an exam assignment has its deadline set at the exact same time the exam period is scheduled to end, the deadline is automatically adjusted whenever the exam end-time is changed (even if the *Terminate Now* button is used). Analogically, if the exam assignment is scheduled to become visible to the students at the exact time the exam is scheduled to start, the assignment appearance time is automatically adjusted whenever the exam begin-time is edited (even when the *Start Now* button is used).


### Students monitoring and unlocking

During the exam, all locked students appear on a list visible on the Exam Terms page. This can help the teacher monitor who is already locked in.

![image](https://github.com/user-attachments/assets/384c0886-20cd-4786-9c48-bc38c5c71334)

Also, the teacher may unlock any student in case of a problem (like a hardware malfunction) when the student needs to change location (swap devices). This is meant for very rare situations, and it should be emphasized that the security may be compromised during the transition (after the user is locked and before he/she gets locked from another computer).

### History

All exam terms where **at least one student got locked** in the group are recorded in the history. The past exams are listed on the Exam Terms page.

![image](https://github.com/user-attachments/assets/2f6d1fe0-0352-4101-9a33-98d0e52cfd71)

By selecting a detail of the exam term in history, the list of all locked students appears, displaying the times when each student has locked. Empowered users are also allowed to see the IP address from which the lock was made.
