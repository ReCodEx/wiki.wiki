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
- Open review (visible to/editable by teachers, not visible to the student yet).
- Closed review (all comments become visible to the student; teachers may still add/edit comments, but each edit triggers a notification).

Newly created (submitted) solutions have no reviews. The review may be created by the *Start Review* button. There is also a *Mark as Reviewed* button, which technically creates a new review and immediately closes it without any comments. In this case, the empty review is merely a marker that the solution was checked by the teacher, but there is no need for any feedback.

![image](https://github.com/user-attachments/assets/79de3093-fa63-4427-a14e-a39968cdf484)

Once the review is opened, the teacher may add comments to individual lines of code by double-clicking them or create the review summary (by clicking on its *Create* button):

![image](https://github.com/user-attachments/assets/31e7a018-70c1-49d3-81c4-15ab11fea97a)

Once the review is closed (by clicking the *Close Review* button), an email notification is sent to the student, and all comments become visible to him/her. The review may be deleted (along with all comments) by clicking the *Erase Review* button without the student's knowledge.

![image](https://github.com/user-attachments/assets/a4b4e531-c543-4689-9348-0c4adfc4002c)

A closed review may be reverted to the open state by the *Reopen Review* button, and it can also be deleted (erase button). Any such action sends a notification to the student, and it might create confusion, so these actions should be used only in special cases and explained to the student (e.g., in the Comments and Notes chat).

### Review requests


## Comment snippets

## E-mail notifications

## Requesting reviews
