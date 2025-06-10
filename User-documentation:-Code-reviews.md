# The page is being prepared

## About

Teachers may perform code reviews for submitted solutions on the *Submitted Files* page. Unlike modern code-versioning systems (such as GitHub), there can be at most one review per solution. Comments may be added to the review by multiple teachers (who must be admins or supervisors of the group). Comment messages may be associated with particular lines (in particular submitted files), plus there is a *Review summary* comment at the top. There may be multiple independent comments per line, but only one review summary per whole solution.

There are two types of comments:
- `issues` indicate serious problems that are expected to be fixed by the student. Usually, having an issue in the code is a cause for reducing/not granting points or the acceptance flag. Issues are emphasized by a red background. Furthermore, issue count is displayed in the *reviewed* icon tooltip and it affects the icon itself (0 issues are indicated by a green icon, meaning everything was fine).
- `comments` are regular comments that can be used for any other purposes (praising the student for good work, providing extra hints or alternatives, or warning about less serious issues that do not have to be fixed by the student).

TODO -- illustration of solutions with review icons

### Review lifecycle

A solution's review may be in 3 different states:
- No review
- Open review (issues/comments are visible to and editable by teachers; not visible to the student yet).
- Closed review (all issues and comments become visible to the student; teachers may still add/edit comments, but each edit triggers a notification).

Newly created (submitted) solutions have no reviews. The review may be created by the *Start Review* button. There is also a *Mark as Reviewed* button, which technically creates a new review and immediately closes it without any comments. In this case, the empty review is merely a marker that the solution was checked by the teacher, but there is no need for any feedback.

![image](https://github.com/user-attachments/assets/79de3093-fa63-4427-a14e-a39968cdf484)

Once the review is opened, the teacher may add comments to individual lines of code by double-clicking them or create the review summary (by clicking on its *Create* button):

![image](https://github.com/user-attachments/assets/31e7a018-70c1-49d3-81c4-15ab11fea97a)

Once the review is closed (by clicking the *Close Review* button), an email notification is sent to the student, and all comments become visible to him/her. The review may be deleted (along with all comments) by clicking the *Erase Review* button without the student's knowledge.

![image](https://github.com/user-attachments/assets/a4b4e531-c543-4689-9348-0c4adfc4002c)

A closed review may be reverted to the open state by the *Reopen Review* button, and it can also be deleted (erase button). Any such action sends a notification to the student, and it might create confusion, so these actions should be used only in special cases and explained to the student (e.g., in the Comments and Notes chat).

![image](https://github.com/user-attachments/assets/5f8ca1a6-77ad-4ce5-be64-b00c6f3b8317)


### Review requests

If a solution has no (closed) review, a student may request it (using the *Request Review* button). This is usually done to indicate which of the submitted solutions is the one that is ready for inspection. The review request is only a flag of a solution entity that should draw the attention of the teacher. Furthermore, a teacher can see a list of all review requests on the *Dashboard* page.

The request review flag may also be set by any group admin, but such action should be first discussed with the student. Both the student and the teacher may also remove the flag (*Cancel Review Request*). The flag is removed automatically once a review is created **and closed**.


## Comment and comment snippets

Comments are added and edited by a simple form that appears right below the commented line. The comments are written in Markdown syntax. The *Issue* checkbox at the bottom is used to switch between *regular comments* and *issues* (as explained above).

![image](https://github.com/user-attachments/assets/1975a218-a299-4ba8-9756-7d555fd4b92b)

Once a comment is saved, the edit form can be reopened by the edit icon (yellow) or removed by the delete icon (red) right next to the author's name.

![image](https://github.com/user-attachments/assets/a393aa8b-983c-4b8d-9696-d5b9c7abcbd0)


### Snippets

Reviewing many solutions to the same assignment often reveals similar mistakes made by the students. Therefore, it might be useful to prepare Markdown comment fragments that explain the problem, which can be easily pasted into the comment form.

For this purpose, the system offers *Comment snippets*. A user may keep up to 10 snippets stored in slots labeled by digits (so each slot can be easily saved/loaded by a keyboard shortcut during typing). When the comment form is opened, the following shortcuts operate the snippets:
- `Ctrl+Alt+[num]` takes the selected text in the form and saves it into a snippet slot denoted `[num]`. E.g., `Ctrl+Alt+2` saves snippet #2. If no text is selected in the form, the whole comment is stored (unless the form is empty).
- `Ctrl+[num]` inserts snippet `[num]` at the current cursor location. The insertion works similarly to pasting (`Ctrl+V`), so multiple snippets can be easily inserted into one comment.

The blue icon below the comment input opens a dialog where the snippet slots can be managed in more detail.

TODO -- picture

The snippets are stored in the browser's [`localStorage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage). That means the snippets are persistent within the internal memory of the browser (on the host computer). Currently, the snippets are not stored on the server side (but this option is kept as a possibility for future improvements).

## E-mail notifications
